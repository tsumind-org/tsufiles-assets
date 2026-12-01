# tsufiles-assets

Tệp build bên thứ ba mà [TsuFiles](https://github.com/tsumind-org/tsufiles) tải lúc build, đăng trên **Release bất biến**
(immutable releases) và ghim SHA-256 trong script build của TsuFiles. Thay cho máy chủ upstream `dl.filee.sh`.

Repo chỉ chứa tệp nguyên vẹn như bản gốc - không sửa, không build lại ở đây. Mỗi tệp được đối chiếu SHA-256 với giá trị
đã ghim trong TsuFiles trước khi đăng.

| Release (thẻ) | Tệp | SHA-256 | Nguồn | Giấy phép |
| --- | --- | --- | --- | --- |
| `fonts-noto-28b15b4` | `NotoSans-Regular.ttf` | `478c558ea716033cd60c03438f628dfa75694dcf6b5f6d505a2f05fd2b4f3823` | [notofonts.github.io @ 28b15b4](https://github.com/notofonts/notofonts.github.io/tree/28b15b4b43b7bed62b5cf6e6b0b5ff5846270535/fonts/NotoSans/hinted/ttf) | [OFL 1.1](licenses/NotoSans-OFL-1.1.txt) |
| `fonts-noto-28b15b4` | `NotoSans-Medium.ttf` | `635d93d1131d791f2576de90b3bb0f7cdf61929906e8420a61b5f7f8e76420bb` | như trên | OFL 1.1 |
| `fonts-noto-28b15b4` | `NotoSans-Bold.ttf` | `1df075a380fc7cb898acf64c1f7b3b4dd780de3caa860178bf929de35817a913` | như trên | OFL 1.1 |
| `magick-native-2026.1010.1943` | `Magick.Native-Q8-arm64.dll.dylib` | `d8c4f6733e50e3457d5324291d1f96cb859d8f2e8983c94fd405b07c89a14e6d` | build macOS 13 của Magick.Native 2026.1010.1943 (Magick.NET 15.0.0), workflow `magick-native-macos.yml` | [ImageMagick](licenses/ImageMagick-LICENSE.txt) / Apache-2.0 |
| `magick-native-2026.1010.1943` | `Magick.Native-Q8-x64.dll.dylib` | `40852de95f53128cb0a77edc6857eb62d0e866ef1c34de42673b539c1bd4a898` | như trên | như trên |
| `rhwp-0.8.7-win-arm64` | `rhwp-v0.8.7-windows-aarch64.zip` | `eac4f747115aa061208fb20e2727e67c8a8ae6aaa60d74f139a9dd6bcba83172` | [rhwp](https://github.com/edwardkim/rhwp) v0.8.7 build Windows ARM64 không sửa mã (`windows-arm64-native.yml`) | [MIT](licenses/rhwp-MIT.txt) |

## Kiểm tệp

```bash
gh release download <thẻ> -R tsumind-org/tsufiles-assets
sha256sum -c SHA256SUMS.txt
```

## Thêm hoặc nâng phiên bản

Tạo Release MỚI (thẻ mới), không sửa Release cũ - nhánh cũ của TsuFiles vẫn ghim tệp cũ. Ghi SHA-256 vào script build
của TsuFiles (`build/fetch-*.ps1`) trong cùng PR với việc nâng phiên bản.
