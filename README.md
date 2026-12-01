# 這個分支只做一件事：把 stayyounglab.com 轉到台北羽球冬令營

2026-12-01 Ryan 決定關掉 Stay Young 主網頁，但「原本主網頁的連結都指到台大站」。
所以這個分支只放一張轉址頁（`index.html` ＋ `404.html` catch-all），
`stayyounglab.com` 底下**任何路徑**都會轉到 `https://ntu-badminton.stayyounglab.com/`。

主站的原始內容仍在 `master` 分支，**沒有對外**。

復原成完整主站：把 GitHub Pages 來源切回 `master`
（指令見 `00_共用工作區/主站關閉_復原說明.md`）。
