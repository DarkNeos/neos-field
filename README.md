# neos-field

Neos 的场地图资源仓库。原始素材来自 [ygopro-images-field](https://code.moenext.com/mycard/ygopro-images-field)，此仓库保存转换后的 WebP、可用卡号和上游提交，主项目通过 Git submodule 固定资源版本。

## 自动同步

[Sync field artwork](https://github.com/DarkNeos/neos-field/actions/workflows/sync-field-artwork.yml) 定于每天北京时间 11:45 检查上游。在 Actions 页面点击 **Run workflow** 可以手动运行，`revision` 指定上游分支或提交，默认 `master`。对转换脚本或工作流的拉取请求只运行测试；这些改动合入 `main` 后才同步发布。

定时检查每次都会启动 CI，但先检查上游提交。上游提交、转换器版本和参数未变，且已发布资源完整时，跳过原图下载和转换。需要更新时，CI 拉取上游 `field/`，用 `cwebp -q 85 -m 6` 转换数字卡号图片。

所有图片转换成功后，才替换 WebP、清单和来源信息；上游删除的图片同步移除。同步在 Debian Bookworm 容器中运行，使用与迁移前相同的转换器。只有 `artwork/` 发生变化时，工作流才使用 GitHub 提供的 `GITHUB_TOKEN` 把结果提交到本仓库的 `main`，无需另配推送密钥。

所有生成内容都位于 `artwork/`，一次转换整体替换该目录：

- `public/neos-assets/fields/<卡号>.webp`：可直接发布的场地图。
- `manifest.json`：按卡号排序的可用图片清单，供前端导入。
- `source.json`：上游地址、提交、数量、转换器版本和参数。

## 本地转换

需要 Python 3.10 以上、Git 和 `cwebp`。macOS 可以安装 `brew install webp`，Debian/Ubuntu 可以安装 `apt-get install git webp`。

```sh
python3 -m unittest discover -s tests -v
python3 scripts/sync-field-artwork.py
# 指定上游版本
python3 scripts/sync-field-artwork.py --revision <上游提交>
# 使用已下载的原图，revision 用于记录来源
python3 scripts/sync-field-artwork.py /path/to/field --revision <上游提交>
```

## 在 Neos 中更新依赖

[DarkNeos/neos-ts](https://github.com/DarkNeos/neos-ts) 中的子模块目录保留旧拼写 `neos-filed`。初始化会检出主项目已经固定的提交；更新才会采用本仓库的最新 `main`，需要把新的子模块提交指针纳入主项目提交。

```sh
# 在 neos-ts 根目录初始化
git submodule update --init -- neos-filed
# 更新到最新资源
git submodule update --init --remote -- neos-filed
git add neos-filed
git commit -m "chore: update field artwork"
```

Neos 的 Vite `publicDir` 指向 `neos-filed/artwork/public`，开发和生产构建均使用 `/neos-assets/fields/<卡号>.webp`。前端清单从 `neos-filed/artwork/manifest.json` 导入，和图片固定在同一子模块提交中。
