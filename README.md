# neos-filed

Neos 的场地图资源仓库。原始素材来自 [ygopro-images-field](https://code.moenext.com/mycard/ygopro-images-field)，此仓库保存转换后的 WebP、可用卡号和上游提交，主项目通过 Git submodule 固定资源版本。

## 自动同步

已启用[每日同步任务](https://code.moenext.com/hex/neos-filed/pipeline_schedules)，每天北京时间 11:45 检查上游，目标分支为 `main`。也可通过 [Run pipeline](https://code.moenext.com/hex/neos-filed/pipelines/new) 手动运行，变量 `FIELD_REVISION` 用于指定上游分支或提交，默认 `master`。转换脚本和测试修改后也会运行同步，Merge Request 只运行测试。

定时检查每次都会启动 CI，但先检查上游提交。上游提交、转换器版本和参数未变，且已发布资源完整时，跳过原图下载和转换。需要更新时，CI 拉取上游 `field/`，用 `cwebp -q 85 -m 6` 转换数字卡号图片。

CI 拉取本仓库时最多尝试三次，减少 GitLab 临时返回 HTTP 500 对每日任务的影响，使用的是 [GitLab Runner 的仓库拉取重试配置](https://docs.gitlab.com/ci/runners/configure_runners/#job-stages-attempts)。

所有图片转换成功后，才替换 WebP、清单和来源信息；上游删除的图片同步移除。没有内容变化时不创建提交，生成提交带有 `[skip ci]`，避免同步循环。

首次配置需要在 GitLab 完成以下设置：

1. 使用 `main` 为默认分支，将仓库设为 public，使 Neos 能通过 HTTPS 拉取该素材依赖。
2. 使用带 `docker` 标签的共享 Docker Runner，转换在指定镜像内运行。
3. GitLab 12.9 不支持 `CI_JOB_TOKEN` 回写，使用只绑定本仓库的 deploy key 并允许写入。私钥以单行 Base64 保存为 masked、protected CI 变量 `FIELD_SYNC_SSH_KEY_B64`，`main` 设为受保护分支。SSH 使用 `ci/gitlab-known-hosts` 中已核对的服务器公钥，不在运行时重新信任未知主机。
4. 创建 Pipeline schedule，目标 `main`、时区 `Asia/Shanghai`、cron `45 11 * * *`，即每天北京时间 11:45 检查上游。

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

首次初始化与更新资源是两个操作。初始化会检出主项目已经固定的提交；更新会采用本仓库的最新 `main`，需要把新的子模块提交指针纳入主项目提交。

```sh
# 在 neos-ts 根目录初始化
git submodule update --init -- neos-filed
# 更新到最新资源
git submodule update --init --remote -- neos-filed
git add neos-filed
git commit -m "chore: update field artwork"
```

Neos 的 Vite `publicDir` 指向 `neos-filed/artwork/public`，开发和生产构建均使用 `/neos-assets/fields/<卡号>.webp`。前端清单从 `neos-filed/artwork/manifest.json` 导入，和图片固定在同一子模块提交中。
