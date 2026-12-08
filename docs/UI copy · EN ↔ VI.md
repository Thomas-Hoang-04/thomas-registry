# UI copy · English ↔ Vietnamese

The words people see on each screen. Edit any cell before it goes into the app.

Keys ending in `.short` are the phone labels for tabs. They must fit on one line
at 360 px, in both languages.

Keys nest at each dot in `en.json` and `vi.json`, as next-intl requires, so no
key is also the start of another. A string that names a group of keys ends in
`.label`: `repo.removeTag.label` beside `repo.removeTag.title`.

English strings that hold a number use ICU plural forms, which next-intl reads
as written: `{count, plural, one {# tag} other {# tags}}`, where `#` is the
number. Vietnamese has one form, so its column keeps plain `{count}`.

Screen-reader labels have keys too (the section before Messages), so screen
readers hear them in both languages.

## Words

| English | Tiếng Việt |
| --- | --- |
| repository | kho lưu trữ (kho) |
| image, tag | image, tag |
| push / pull | đẩy lên / tải về |
| passkey | khóa truy cập |
| storage cleanup | dọn dẹp lưu trữ |
| tag cleanup | dọn tag cũ |
| security issue | lỗ hổng bảo mật |
| admin / member | quản trị viên / thành viên |

## Menu, top bar and buttons

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `app.name` | Thomas' Hub | Thomas' Hub |
| `nav.overview` | Overview | Tổng quan |
| `nav.repositories` | Repositories | Kho lưu trữ |
| `nav.activity` | Activity | Hoạt động |
| `nav.users` | Users | Người dùng |
| `nav.settings` | Settings | Cài đặt |
| `nav.signOut` | Sign out | Đăng xuất |
| `nav.menu` | Menu | Menu |
| `topbar.online` | Online · last updated {time} | Đang hoạt động · cập nhật lần cuối {time} |
| `topbar.offline` | Offline | Mất kết nối |
| `role.admin` | Admin | Quản trị viên |
| `role.member` | Member | Thành viên |
| `role.system` | System | Hệ thống |
| `theme.label` | Theme | Giao diện |
| `theme.light` | Light | Sáng |
| `theme.dark` | Dark | Tối |
| `theme.system` | System | Theo hệ thống |
| `language` | Language | Ngôn ngữ |
| `common.copy` | Copy | Sao chép |
| `common.copied` | Copied | Đã sao chép |
| `common.cancel` | Cancel | Hủy |
| `common.save` | Save | Lưu |
| `common.edit` | Edit | Sửa |
| `common.continue` | Continue | Tiếp tục |
| `common.close` | Close | Đóng |
| `common.done` | Done | Xong |
| `common.retry` | Try again | Thử lại |
| `common.refresh` | Refresh | Làm mới |
| `common.showMore` | Show more | Xem thêm |

## Times

Every other time comes from Intl, in the forms the front-end plan's Copy section
lists. `s` and `min` are abbreviations, so they keep one form.

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `time.justNow` | just now | vừa xong |
| `time.seconds` | {count} s | {count} giây |
| `time.minutes` | {count} min | {count} phút |

## Sign in

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `auth.title` | Sign in | Đăng nhập |
| `auth.username` | Username | Tên đăng nhập |
| `auth.password` | Password | Mật khẩu |
| `auth.showPassword` | Show password | Hiện mật khẩu |
| `auth.hidePassword` | Hide password | Ẩn mật khẩu |
| `auth.submit` | Sign in | Đăng nhập |
| `auth.or` | or | hoặc |
| `auth.passkey` | Sign in with a passkey | Đăng nhập bằng khóa truy cập |
| `auth.passkeyHint` | Use your fingerprint, face or screen lock | Dùng vân tay, khuôn mặt hoặc khóa màn hình |
| `auth.wrong` | Wrong username or password | Sai tên đăng nhập hoặc mật khẩu |
| `auth.tooMany` | Too many tries. Wait a minute and try again. | Thử quá nhiều lần. Hãy đợi một phút rồi thử lại. |
| `auth.passkeyFailed` | Couldn't sign in with your passkey | Không đăng nhập được bằng khóa truy cập |
| `auth.blocked` | Too many wrong passwords from your network. Try again in an hour. | Có quá nhiều lần nhập sai mật khẩu từ mạng của bạn. Hãy thử lại sau một giờ. |

## Overview

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `overview.title` | Overview | Tổng quan |
| `overview.repositories` | Repositories | Kho lưu trữ |
| `overview.tags` | Tags | Tag |
| `overview.images` | Images | Image |
| `overview.used` | Image storage | Dung lượng image |
| `overview.free` | Disk free · {total} total | Ổ đĩa trống · tổng {total} |
| `overview.byRepo` | Space by repository | Dung lượng theo kho |
| `overview.cleanup.label` | Storage cleanup | Dọn dẹp lưu trữ |
| `overview.cleanup.last` | Last run | Lần trước |
| `overview.cleanup.next` | Next run | Lần tới |
| `overview.cleanup.done` | Done | Hoàn tất |
| `overview.cleanup.failed` | Failed | Thất bại |
| `overview.cleanup.result` | {count, plural, one {Removed # unused file} other {Removed # unused files}} | Đã xóa {count} tệp không còn dùng |
| `overview.cleanup.dryRun` | {count, plural, one {Would remove # unused file (dry run)} other {Would remove # unused files (dry run)}} | Sẽ xóa {count} tệp không còn dùng (chạy thử) |
| `overview.attention.label` | Needs attention | Cần chú ý |
| `overview.attention.text` | {count, plural, one {# image has serious security issues} other {# images have serious security issues}} | {count} image có lỗ hổng bảo mật nghiêm trọng |
| `overview.recent.label` | Recently pushed | Mới đẩy lên |
| `overview.recent.all` | See all activity | Xem tất cả hoạt động |
| `overview.recent.image` | Image | Image |
| `overview.recent.by` | By | Người đẩy |
| `overview.recent.when` | When | Thời gian |

## Repositories

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `repos.title` | Repositories | Kho lưu trữ |
| `repos.search` | Search repositories | Tìm kho |
| `repos.sort.name` | Name | Tên |
| `repos.sort.recent` | Recently pushed | Mới đẩy lên |
| `repos.sort.size` | Size | Dung lượng |
| `repos.sort.pulls` | Most pulled | Tải nhiều nhất |
| `repos.sort.label` | Sort by | Sắp xếp theo |
| `repos.col.name` | Name | Tên |
| `repos.col.tags` | Tags | Tag |
| `repos.col.size` | Size | Dung lượng |
| `repos.col.pulls` | Pulls | Lượt tải |
| `repos.col.lastPush` | Last push | Lần đẩy gần nhất |
| `repos.by` | by {user} | bởi {user} |
| `repos.howToPush` | How to push | Cách đẩy image |
| `repos.push.title` | Push an image | Đẩy image lên |
| `repos.push.hint` | Build it on your computer, then run: | Build image trên máy của bạn, rồi chạy: |
| `repos.noMatch` | No repositories match "{query}" | Không tìm thấy kho nào khớp "{query}" |
| `repos.empty` | Nothing here yet. Push an image to get started. | Chưa có kho nào. Hãy đẩy một image lên để bắt đầu. |

## Repository page

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `repo.summary` | {tags, plural, one {# tag} other {# tags}} · {size} · {pulls, plural, one {# pull} other {# pulls}} | {tags} tag · {size} · {pulls} lượt tải |
| `repo.copyPull` | Copy pull command | Sao chép lệnh tải |
| `repo.tab.tags` | Tags | Tag |
| `repo.tab.activity` | Activity | Hoạt động |
| `repo.tab.cleanup.label` | Tag cleanup | Dọn tag cũ |
| `repo.tab.cleanup.short` | Cleanup | Dọn tag |
| `repo.filter` | Filter tags | Lọc tag |
| `repo.sort.newest` | Newest | Mới nhất |
| `repo.sort.name` | Name | Tên |
| `repo.col.tag` | Tag | Tag |
| `repo.col.id` | ID | Định danh |
| `repo.col.platforms` | Runs on | Nền tảng |
| `repo.col.size` | Size | Dung lượng |
| `repo.col.pulls` | Pulls | Lượt tải |
| `repo.col.security` | Security | Bảo mật |
| `repo.col.pushed` | Pushed | Đẩy lên |
| `repo.sameAs` | same as {tag} | trùng {tag} |
| `repo.artifact` | Artifact | Artifact |
| `security.critical` | {count} critical | {count} nghiêm trọng |
| `security.high` | {count} high | {count} cao |
| `security.ok` | No known issues | Chưa phát hiện lỗ hổng |
| `security.notChecked` | Not checked yet | Chưa kiểm tra |
| `repo.removeTag.label` | Remove tag | Gỡ tag |
| `repo.deleteImage.label` | Delete image | Xóa image |
| `repo.removeTag.title` | Remove {tag}? | Gỡ tag {tag}? |
| `repo.removeTag.body` | The image stays if another tag uses it. | Image vẫn được giữ nếu còn tag khác dùng. |
| `repo.deleteImage.title` | Delete this image? | Xóa image này? |
| `repo.deleteImage.body` | These tags will be removed too: | Các tag sau cũng sẽ bị gỡ: |
| `repo.deleteImage.confirm` | {count, plural, one {Delete image and # tag} other {Delete image and # tags}} | Xóa image và {count} tag |
| `repo.removed` | Removed {tag} | Đã gỡ tag {tag} |
| `repo.deleted` | Image deleted | Đã xóa image |
| `repo.noTags` | No tags match | Không có tag nào khớp |

## Image page

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `image.alsoTagged` | also tagged | còn có tag |
| `image.attestations` | {count, plural, one {# attestation} other {# attestations}} | {count} đã chứng thực |
| `image.meta` | Pushed {time} by {user} · {pulls, plural, one {# pull} other {# pulls}} | Đẩy lên {time} bởi {user} · {pulls} lượt tải |
| `image.metaNoOwner` | Pushed {time} · {pulls, plural, one {# pull} other {# pulls}} | Đẩy lên {time} · {pulls} lượt tải |
| `image.copyPull` | Copy pull command | Sao chép lệnh tải |
| `image.platform` | Platform | Nền tảng |
| `image.details` | Details | Chi tiết |
| `image.startCommand` | Start command | Lệnh khởi chạy |
| `image.runsAs` | Runs as UID | Mã người dùng |
| `image.folder` | Working folder | Thư mục làm việc |
| `image.ports` | Ports | Cổng |
| `image.env` | Environment | Biến môi trường |
| `image.labels` | Labels | Nhãn |
| `image.size` | Size | Dung lượng |
| `image.created` | Created | Ngày tạo |
| `image.steps` | Build steps | Các bước build |
| `image.step` | Step | Bước |
| `image.compression` | Compression | Nén |
| `image.security` | Security issues | Lỗ hổng bảo mật |
| `image.checked` | Checked {time} | Kiểm tra {time} |
| `image.checkNow` | Check now | Kiểm tra ngay |
| `image.checkingSoon` | Checking soon | Sắp kiểm tra |
| `severity.critical` | Critical | Nghiêm trọng |
| `severity.high` | High | Cao |
| `severity.medium` | Medium | Trung bình |
| `severity.low` | Low | Thấp |
| `image.col.issue` | Issue | Lỗ hổng |
| `image.col.level` | Level | Mức độ |
| `image.col.package` | Package | Gói |
| `image.col.yourVersion` | Your version | Bản đang dùng |
| `image.col.fixedIn` | Fixed in | Bản đã sửa |
| `image.col.description` | Description | Mô tả |
| `image.noFix` | No fix yet | Chưa có bản sửa |
| `image.pickLevel` | Pick a level to see issues | Chọn mức độ để xem lỗ hổng |

## Activity

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `activity.title` | Activity | Hoạt động |
| `activity.filter.all` | All | Tất cả |
| `activity.filter.push` | Pushes | Đẩy lên |
| `activity.filter.pull` | Pulls | Tải về |
| `activity.filter.delete` | Deletes | Xóa |
| `activity.filter.cleanup` | Cleanup | Dọn tag |
| `activity.show` | Show | Hiển thị |
| `activity.searchRepo` | Filter by repository | Lọc theo kho |
| `activity.col.time` | Time | Thời gian |
| `activity.col.action` | Action | Thao tác |
| `activity.col.image` | Image | Image |
| `activity.col.by` | By | Người thực hiện |
| `activity.col.tool` | Tool | Công cụ |
| `activity.tool.hub` | Thomas' Hub | Thomas' Hub |
| `activity.tool.general` | General rule | Quy tắc chung |
| `activity.tool.custom` | Custom rule | Quy tắc riêng |
| `activity.pushed` | Pushed | Đẩy lên |
| `activity.pulled` | Pulled | Tải về |
| `activity.deleted` | Deleted | Đã xóa |
| `activity.cleaned` | Cleaned up | Dọn tự động |
| `activity.hidden` | Hidden | Ẩn |
| `activity.hiddenTip` | Only admins can see who pulled | Chỉ quản trị viên xem được ai đã tải về |
| `activity.unexpected.label` | Unexpected | Bất thường |
| `activity.unexpected.address` | Came from outside the hub | Đến từ bên ngoài hub |
| `activity.unexpected.client` | Made by a tool the hub doesn't use | Do một công cụ mà hub không dùng |
| `activity.unexpected.request` | A request the hub never makes | Yêu cầu mà hub không bao giờ gửi |
| `activity.unexpected.timing` | No security check was running | Không có lượt kiểm tra bảo mật nào đang chạy |
| `activity.auto` | Automatic | Tự động |
| `activity.empty` | No activity yet | Chưa có hoạt động nào |
| `activity.noMatch` | Nothing matches these filters | Không có hoạt động nào khớp bộ lọc |

## Users (admins)

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `users.title` | Users | Người dùng |
| `users.add.label` | Add user | Thêm người dùng |
| `users.col.name` | Username | Tên đăng nhập |
| `users.col.role` | Role | Vai trò |
| `users.col.passkeys` | Passkeys | Khóa truy cập |
| `users.col.images` | Images | Image |
| `users.col.lastSignIn` | Last sign-in | Đăng nhập gần nhất |
| `users.you` | You | Bạn |
| `users.never` | Never | Chưa đăng nhập |
| `users.resetPassword` | Reset password for {username} | Đặt lại mật khẩu cho {username} |
| `users.remove.label` | Remove {username} | Xóa {username} |
| `users.tip.self` | Change your own password in Settings | Đổi mật khẩu của bạn trong Cài đặt |
| `users.tip.admin` | Admins can't be removed | Không thể xóa quản trị viên |
| `users.tip.system` | Used by the hub itself | Tài khoản hệ thống của Hub |
| `users.tip.reset` | Sign {username} out and give them a new password | Đăng xuất {username} và cấp mật khẩu mới |
| `users.add.nameHint` | Lowercase letters, numbers, - and \_ | Chữ thường, số, - và \_ |
| `users.add.note` | A password will be created for them. | Mật khẩu sẽ được tạo tự động. |
| `users.add.submit` | Add | Thêm |
| `users.nameTaken` | That username is taken | Tên đăng nhập này đã có người dùng |
| `users.nameInvalid` | Use 3–32 lowercase letters, numbers, - or \_ | Chỉ dùng 3–32 ký tự: chữ thường, số, - hoặc \_ |
| `users.password.title` | {username}'s password | Mật khẩu của {username} |
| `users.password.once` | You won't see this again. Copy it and send it to {username} privately. | Mật khẩu này sẽ không hiện lại. Sao chép rồi gửi riêng cho {username} để đăng nhập. |
| `users.password.docker` | Sign in to Docker | Đăng nhập Docker |
| `users.password.copied` | I've copied the password | Tôi đã sao chép mật khẩu |
| `users.reset.title` | Reset {username}'s password? | Đặt lại mật khẩu của {username}? |
| `users.reset.body` | {username} will be signed out, and the old password will stop working. | {username} sẽ bị đăng xuất và mật khẩu cũ sẽ không dùng được nữa. |
| `users.reset.passkeys` | Also remove their passkeys | Xóa luôn khóa truy cập của {username} |
| `users.reset.submit` | Reset | Đặt lại |
| `users.remove.title` | Remove {username}? | Xóa {username}? |
| `users.remove.body` | They lose access right away. Their images stay. | {username} sẽ mất quyền truy cập ngay. Image của {username} vẫn được giữ. |
| `users.remove.submit` | Remove | Xóa |
| `users.added` | Added {username} | Đã thêm {username} |
| `users.passwordReset` | Password reset | Đã đặt lại mật khẩu |
| `users.removed` | Removed {username} | Đã xóa {username} |

## Settings › Account

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `settings.title` | Settings | Cài đặt |
| `settings.account` | Account | Tài khoản |
| `settings.cleanup.label` | Tag cleanup | Dọn tag cũ |
| `settings.cleanup.short` | Cleanup | Dọn tag |
| `settings.security.label` | Security checks | Kiểm tra bảo mật |
| `settings.security.short` | Security | Bảo mật |
| `account.canManageAll` | You can manage any image | Bạn có thể quản lý mọi image |
| `account.canManageOwn` | You can manage images you pushed | Bạn có thể quản lý image do mình đẩy lên |
| `account.docker` | Sign in to Docker | Đăng nhập Docker |
| `password.title` | Change password | Đổi mật khẩu |
| `password.hint` | Other devices will be signed out. Use the new password with Docker on CLI too. | Các thiết bị khác sẽ bị đăng xuất. Hãy đổi sang mật khẩu mới khi đăng nhập Docker trên CLI. |
| `password.current` | Current password | Mật khẩu hiện tại |
| `password.new` | New password | Mật khẩu mới |
| `password.confirm` | Confirm new password | Nhập lại mật khẩu mới |
| `password.rule` | 12–72 characters, no accents | 12–72 ký tự, không dấu |
| `password.mismatch` | Passwords don't match | Mật khẩu không khớp |
| `password.wrong` | Current password is wrong | Mật khẩu hiện tại không đúng |
| `password.changed` | Password changed | Đã đổi mật khẩu |
| `passkeys.title` | Passkeys | Khóa truy cập |
| `passkeys.hint` | Sign in with your fingerprint, face or screen lock. | Đăng nhập bằng vân tay, khuôn mặt hoặc khóa màn hình. |
| `passkeys.add` | Add passkey | Thêm khóa truy cập |
| `passkeys.synced` | Synced | Đã đồng bộ |
| `passkeys.syncedWith` | Synced with {provider} | Đã đồng bộ với {provider} |
| `passkeys.meta` | Added {date} · last used {time} | Thêm ngày {date} · dùng lần cuối {time} |
| `passkeys.unused` | Added {date} · never used | Thêm ngày {date} · chưa dùng |
| `passkeys.empty` | No passkeys yet | Chưa có khóa truy cập nào |
| `passkeys.confirm.title` | Enter your password | Nhập mật khẩu |
| `passkeys.confirm.body` | Confirm it's you before adding a passkey. | Xác nhận danh tính trước khi thêm khóa truy cập. |
| `passkeys.name.title` | Name this passkey | Đặt tên cho khóa truy cập |
| `passkeys.name.label` | Name | Tên |
| `passkeys.rename.title` | Rename passkey | Đổi tên khóa truy cập |
| `passkeys.remove.title` | Remove this passkey? | Xóa khóa truy cập này? |
| `passkeys.remove.body` | You won't be able to sign in with it anymore. | Bạn sẽ không thể đăng nhập bằng khóa này nữa. |
| `passkeys.remove.submit` | Remove | Xóa |
| `passkeys.added` | Passkey added | Đã thêm khóa truy cập |
| `passkeys.renamed` | Passkey renamed | Đã đổi tên khóa truy cập |
| `passkeys.removed` | Passkey removed | Đã xóa khóa truy cập |
| `passkeys.cancelled` | Passkey wasn't added | Chưa thêm được khóa truy cập |

## Settings › Tag cleanup

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `cleanup.intro` | Old tags are removed every night at 02:30. | Tag cũ được gỡ lúc 02:30 mỗi đêm. |
| `cleanup.general` | Rule for all repositories | Quy tắc chung |
| `cleanup.mode.preview` | Preview only | Chỉ xem trước |
| `cleanup.mode.on` | On | Kích hoạt |
| `cleanup.keep.label` | Always keep the newest | Luôn giữ |
| `cleanup.keep.unit` | tags | tag mới nhất |
| `cleanup.older.label` | Remove the rest after | Gỡ các tag còn lại sau |
| `cleanup.older.unit` | days | ngày |
| `cleanup.protect.label` | Never remove | Không bao giờ gỡ |
| `cleanup.protect.add` | Add a name, e.g. release-\* | Thêm tên, VD: release-\* |
| `cleanup.protect.hint` | Use \* to match anything | Dùng \* để khớp mọi ký tự |
| `cleanup.unsaved` | Unsaved changes | Chưa lưu thay đổi |
| `cleanup.discard` | Discard | Bỏ thay đổi |
| `cleanup.preview.label` | Removed tonight | Sẽ gỡ đêm nay |
| `cleanup.preview.count` | {count, plural, one {# tag} other {# tags}} | {count} tag |
| `cleanup.preview.none` | Nothing to remove tonight | Đêm nay không có tag nào bị gỡ |
| `cleanup.col.repo` | Repository | Kho |
| `cleanup.col.pushed` | Pushed | Đẩy lên |
| `cleanup.col.rule` | Rule | Quy tắc |
| `cleanup.rule.general` | General | Chung |
| `cleanup.rule.custom` | Custom | Riêng |
| `cleanup.approx` | Approximate time | Thời gian ước tính |
| `cleanup.custom.label` | Custom rules | Quy tắc riêng |
| `cleanup.custom.add` | Add custom rule | Thêm quy tắc riêng |
| `cleanup.col.keep` | Keep | Giữ |
| `cleanup.col.after` | Remove after | Gỡ sau |
| `cleanup.col.mode` | Mode | Chế độ |
| `cleanup.custom.reset.label` | Use general rule | Dùng quy tắc chung |
| `cleanup.turnOn.title` | Turn on tag cleanup? | Kích hoạt dọn tag cũ? |
| `cleanup.turnOn.body` | {count, plural, one {Tonight's run will remove # tag.} other {Tonight's run will remove # tags.}} | Lần chạy đêm nay sẽ gỡ {count} tag. |
| `cleanup.turnOn.later` | Not now | Để sau |
| `cleanup.turnOn.confirm` | Turn on | Kích hoạt |
| `cleanup.saved` | Saved | Đã lưu |
| `cleanup.isOn` | Tag cleanup is on | Đã kích hoạt dọn tag cũ |
| `cleanup.isPreview` | Back to preview only | Đã chuyển về chế độ chỉ xem trước |
| `cleanup.custom.empty` | No custom rules | Chưa có quy tắc riêng nào |
| `cleanup.custom.editTitle` | Rule for {repo} | Quy tắc cho {repo} |
| `cleanup.custom.reset.title` | Use the general rule for {repo}? | Dùng quy tắc chung cho {repo}? |
| `cleanup.custom.reset.body` | Its custom rule will be deleted. | Quy tắc riêng của kho này sẽ bị xóa. |
| `cleanup.repo.title` | Rule for this repository | Quy tắc cho kho này |
| `cleanup.repo.usesGeneral` | Uses the rule for all repositories. | Đang dùng quy tắc chung cho mọi kho. |
| `cleanup.repo.editGeneral` | Edit the general rule | Sửa quy tắc chung |

## Settings › Security checks

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `security.intro` | New images are checked after each push, and every image is checked again each night. | Image mới được kiểm tra sau mỗi lần đẩy lên, và toàn bộ image được kiểm tra lại mỗi đêm. |
| `security.scanner` | Scanner | Trình quét |
| `security.running` | Running | Đang chạy |
| `security.down` | Not running | Không hoạt động |
| `security.data` | Security data | Dữ liệu bảo mật |
| `security.updated` | Updated {time} | Cập nhật {time} |
| `security.coverage.label` | Checked | Đã kiểm tra |
| `security.coverage.value` | {checked} of {total, plural, one {# image} other {# images}} | {checked}/{total} image |
| `security.queue.label` | Queue | Hàng đợi |
| `security.queue.empty` | Nothing waiting | Không có gì đang chờ |
| `security.col.image` | Image | Image |
| `security.col.reason` | Reason | Lý do |
| `security.col.status` | Status | Trạng thái |
| `security.reason.push` | New push | Mới đẩy lên |
| `security.reason.nightly` | Nightly check | Kiểm tra hằng đêm |
| `security.reason.manual` | Asked by {user} | {user} yêu cầu |
| `security.checking` | Checking… | Đang kiểm tra… |
| `security.waiting` | Waiting | Đang chờ |
| `security.recent` | Recent checks | Lần kiểm tra gần đây |
| `security.col.result` | Result | Kết quả |
| `security.col.took` | Took | Thời gian |
| `security.col.finished` | Finished | Xong lúc |
| `security.failed` | Failed | Thất bại |
| `security.tooLong` | Took too long | Quá thời gian |
| `security.scannerDown` | Scanner wasn't running | Trình quét không hoạt động |
| `security.pullFailed` | Couldn't read the image | Không đọc được image |
| `security.checkFailed` | Check stopped with an error | Lần kiểm tra bị dừng do lỗi |
| `security.queued` | Added to the queue | Đã thêm vào hàng đợi |

## Screen-reader labels

Names screen readers announce but the screen never shows: landmarks, groups,
hidden column headers, icon buttons and progress bars. Labels that match a
visible string (Close, Theme, Language, Sort by, Level, Mode) reuse that
string's key.

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `a11y.mainNav` | Main | Menu chính |
| `a11y.breadcrumb` | Breadcrumb | Đường dẫn trang |
| `a11y.actions` | Actions | Thao tác |
| `overview.totals` | Totals | Tổng số |
| `overview.diskUsed` | {percent} percent of the disk used | Đã dùng {percent}% dung lượng đĩa |
| `repo.sections` | Repository sections | Các mục của kho |
| `repo.sortTags` | Sort tags | Sắp xếp tag |
| `repo.copyPullFor` | Copy pull command for {tag} | Sao chép lệnh tải {tag} |
| `repo.deleteOptions` | Delete options for {tag} | Tùy chọn xóa {tag} |
| `repo.securityLabel` | Security: {badges} | Bảo mật: {badges} |
| `image.layers` | Layers | Lớp |
| `image.vulnerabilities` | Vulnerabilities | Lỗ hổng bảo mật |
| `activity.showActions` | Show actions | Hiển thị thao tác |
| `settings.sections` | Settings sections | Các mục cài đặt |
| `security.coverageLabel` | {checked} of {total, plural, one {# image} other {# images}} checked | Đã kiểm tra {checked}/{total} image |
| `users.password.copy` | Copy password | Sao chép mật khẩu |
| `common.copyDockerLogin` | Copy docker login command | Sao chép lệnh docker login |
| `passkeys.rename.label` | Rename passkey {name} | Đổi tên khóa truy cập {name} |
| `passkeys.remove.label` | Remove passkey {name} | Xóa khóa truy cập {name} |
| `cleanup.protect.remove` | Remove {pattern} | Gỡ {pattern} |

`repo.securityLabel` takes the tag's badge texts joined with commas: "Security:
1 critical, 2 high". `a11y.actions` heads the hidden row-action column on
Repository, Users, Tag cleanup and Security checks.

## Messages

| Key | English | Tiếng Việt |
| --- | --- | --- |
| `error.network` | Can't connect. Check your internet and try again. | Không kết nối được. Hãy kiểm tra mạng rồi thử lại. |
| `error.generic` | Something went wrong. Try again. | Đã có lỗi. Hãy thử lại. |
| `error.notAllowed` | You don't have permission to do this | Bạn không có quyền làm việc này |
| `error.notYours` | You can only delete images you pushed | Bạn chỉ xóa được image do mình đẩy lên |
| `error.changed` | The list just changed. Check it again. | Danh sách vừa thay đổi. Hãy kiểm tra lại. |
| `error.busy` | The registry is busy. Try again in a moment. | Hệ thống đang bận. Hãy thử lại sau ít phút. |
| `error.tooMany` | Too many requests. Wait a minute. | Quá nhiều yêu cầu. Hãy đợi một phút. |
| `error.signedOut` | You've been signed out. Sign in again. | Bạn đã bị đăng xuất. Hãy đăng nhập lại. |
| `state.outdated` | Showing data from {time} | Đang hiển thị dữ liệu lúc {time} |
| `state.adminsOnly` | Only admins can see this page | Chỉ quản trị viên xem được trang này |
| `state.notFound` | Page not found | Không tìm thấy trang |
| `state.home` | Go to Overview | Về Tổng quan |
