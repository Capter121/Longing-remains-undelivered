# 无名海

一个以南宋杭州雨夜河面为界面的中文匿名漂流瓶网站。用户无需注册即可投递、捞取、回信并持续匿名交谈；身份仅保存在当前浏览器中。

## 本地启动

```powershell
pnpm install
Copy-Item .env.example .env.local
pnpm dev
```

未配置 Supabase 时，首页会进入“演示水域”，可完整体验投递、捞信和会话界面。

## Supabase 配置

1. 新建 Supabase 项目，在 Authentication 设置中启用 Anonymous Sign-Ins。
2. 安装 Supabase CLI 后执行 `supabase link --project-ref <project-ref>`。
3. 执行 `supabase db push` 应用 `supabase/migrations` 中的表、RLS、原子 RPC、限流和审核策略。
4. 将 `.env.example` 复制为 `.env.local`，填写项目 URL 与 anon key。`SUPABASE_SERVICE_ROLE_KEY` 仅供服务端运维使用，绝不能暴露给浏览器。

管理员需要普通邮箱账号，并在该用户的 `app_metadata` 中设置 `{"role":"admin"}`。数据库 RLS 是最终权限边界；`/admin` 只展示已通过该声明验证的数据。

## 验证

```powershell
pnpm typecheck
pnpm test
pnpm lint
pnpm build
```

端到端测试首次运行前需安装 Chromium：`pnpm exec playwright install chromium`，随后执行 `pnpm test:e2e`。

## 部署

将仓库导入 Vercel，配置 `.env.example` 中对应的生产环境变量，然后部署。把 `NEXT_PUBLIC_SITE_URL` 和 `ADMIN_ALLOWED_ORIGIN` 改为正式域名，并在 Supabase Auth 的 URL 配置中加入同一域名。

## 隐私与安全

- 不收集姓名、邮箱或公开资料；匿名身份与会话由 Supabase Auth 管理。
- 清理浏览器数据或更换设备后无法恢复原身份与回信。
- 内容只允许纯文字；联系方式和链接会在客户端与数据库两层校验。
- 举报达到阈值后内容自动隐藏，管理员操作会写入不可变审核日志。
