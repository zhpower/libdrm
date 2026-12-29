# libdrm 修改总结

## libdrm 版本信息

- **libdrm 版本**：`2.4.134`（定义于 `meson.build` 的 `project(... version : '2.4.134')`）
- **上游来源**：`https://gitlab.freedesktop.org/mesa/drm.git`
- **上游标签**：`libdrm-2.4.134`

本仓库基于上游 `libdrm-2.4.134` 导入，主要针对 `modetest` 测试工具进行了功能增强和问题修复。

## 提交修改汇总

当前仓库共包含 **3 次提交**，按时间顺序汇总如下：

### 1. `d0b875d` — modetest: add overlay text and mode-by-index features

- **日期**：2026-06-26
- **作者**：Liqiang Zhang
- **规模**：初始导入上游代码共 320 个文件（约 9.3 万行），其中包含 `modetest` 定制功能、`build_modetest.sh` 构建脚本及预编译的 `modetest` 二进制文件。

**主要改动内容：**

1. **初始导入 libdrm 2.4.134 源码**
   - 包含核心库（`xf86drm.c`、`xf86drmMode.c` 等）、各驱动子库（`amdgpu`、`intel`、`radeon`、`nouveau` 等）以及完整的测试程序（`tests/`）。

2. **`modetest` 新增 `-T <text>` 叠加文字显示功能**
   - 在 SMPTE 测试图案（`fill_smpte_rgb16`、`fill_smpte_rgb24`、`fill_smpte_rgb32`）上叠加文字。
   - 支持两行显示：第一行为分辨率及刷新率（如 `1920x1080-60.00Hz`），第二行为用户通过 `-T` 指定的文字。
   - 新增接口 `util_set_overlay_text()` 和 `util_set_overlay_vrefresh()`（位于 `tests/util/pattern.c`、`tests/util/pattern.h`）。

3. **内置 8x8 位图字体，无需依赖 Cairo**
   - 在 `tests/util/pattern.c` 中内置 `font8x8` 点阵字体，覆盖 96 个可打印 ASCII 字符（ASCII 32–126，含大小写字母、数字、标点符号）。
   - 以 2 倍放大（`SCALE = 2`）绘制，采用黑色描边 + 白色填充，保证在不同背景色下清晰可见。
   - 支持 2、3、4 字节每像素（bpp）的像素格式，并带有边界裁剪保护。

4. **`modetest` 支持按索引选择显示模式（Mode Index）**
   - `-s` 参数的模式选择支持 `#<mode index>` 格式（例如 `-s 32:#0`）。
   - 在 `modetest.c` 的 `connector_find_mode()` 中通过 `mode_str[0] == '#'` 解析索引，并从 `connector->modes[index]` 获取对应模式（带越界检查）。
   - 更新了 `usage()` 帮助信息，补充 `#<mode index>` 和 `-T text` 的用法说明。

5. **新增便捷编译脚本 `build_modetest.sh`**
   - 使用 `gcc` 直接编译 `modetest.c`、`buffers.c`、`cursor.c` 及 `pattern.c`、`format.c`、`kms.c`，链接系统 `libdrm.so.2`，输出根目录下的 `modetest` 可执行文件。

### 2. `782e156` — Update README.rst

- **日期**：2026-06-26
- **作者**：zhpower
- **修改文件**：`README.rst`（+4 / -1）

**主要改动内容：**

- 在 `README.rst` 文件开头添加基线说明，注明本仓库基于上游仓库 `https://gitlab.freedesktop.org/mesa/drm.git` 的 `libdrm-2.4.134` 标签。
- 补全文件末尾缺失的换行符。

### 3. `7c12314` — modetest: 翻页测试中将前缓冲内容拷贝到后缓冲

- **日期**：2026-12-29
- **作者**：Liqiang Zhang
- **修改文件**：`tests/modetest/buffers.c`（+24）、`tests/modetest/buffers.h`（+1）、`tests/modetest/modetest.c`（+5），共 3 个文件（+30）

**主要改动内容：**

1. **新增缓冲区复制函数 `bo_copy()`**
   - 函数原型：`int bo_copy(struct bo *dst, struct bo *src)`，声明于 `buffers.h`，实现于 `buffers.c`。
   - 参数检查：若 `dst` 或 `src` 为空指针，或两者 `size` 不一致，直接返回 `-EINVAL`。
   - 执行流程：分别调用 `bo_map()` 映射源缓冲和目标缓冲，使用 `memcpy()` 拷贝 `src->size` 字节数据，最后调用 `bo_unmap()` 解除映射。
   - 错误处理：映射失败时通过 `goto` 清理已映射的资源并返回错误码。

2. **修复 `modetest` 翻页（page flip）测试首帧画面不一致问题**
   - 在 `test_page_flip()` 中，创建后缓冲 `other_bo`（`bo_fb_create()`）成功后，立即调用 `bo_copy(other_bo, dev->mode.bo)` 将前缓冲（当前模式缓冲 `dev->mode.bo`）的内容拷贝到后缓冲。
   - 避免后缓冲初始为空白或未定义内容时，第一次翻页出现画面闪烁或内容突变。
   - 拷贝失败时打印 `"failed to copy front buffer"` 错误信息，并跳转至 `err_rmfb` 清理帧缓冲资源。

## 功能使用示例

```sh
# 设置模式并按索引选择（索引 0），开启翻页测试
./modetest -M <driver> -s <connector_id>:#0 -v

# 在 SMPTE 测试图案上叠加自定义文字
./modetest -M <driver> -s <connector_id>:#0 -F smpte -T "Hello DRM"
```

## 编译说明

### 方式一：使用脚本快速编译 `modetest`

```sh
./build_modetest.sh
```

> 注：该脚本链接的是系统已安装的 `/usr/lib/x86_64-linux-gnu/libdrm.so.2`。

### 方式二：使用 Meson + Ninja 完整编译 libdrm

```sh
meson builddir/
ninja -C builddir/
# 安装（如需安装到系统目录）：
# sudo ninja -C builddir/ install
```
