====================================================================
XE SĂN BÃO - TORNADO INTERCEPT — GÓI ĐÓNG APP CH PLAY
====================================================================
Gói này đóng app theo đúng cách đã thành công với app Ôn Thi Viên
Chức 2026, và né 3 lỗi cũ: (1) mất thư mục assets khi tải lên
GitHub -> gói này CHỈ có file phẳng ở thư mục gốc, không thư mục
con; (2) repo tạo khó -> có bảng đối chiếu file bên dưới để kiểm
tra sau khi tải lên; (3) mua hàng không mở khóa -> có sẵn các
bước test mua bắt buộc trước khi phát hành.

--------------------------------------------------------------------
1) BẢNG ĐỐI CHIẾU FILE (kiểm tra sau khi tải lên GitHub)
--------------------------------------------------------------------
Repo GitHub phải có ĐÚNG 4 file này ở thư mục gốc (không nằm
trong thư mục con nào). Đếm đủ 4 file và đúng dung lượng thì mới
gửi aistudio đóng gói.

  index.html       250.151 byte — toàn bộ game (giao diện,
                     13 xe, 10 level, kịch bản Lebanon 2013,
                     cầu nối thanh toán + quảng cáo)
  three.module.js  1.272.972 byte — thư viện đồ họa 3D
                     Three.js 0.160.0 (đã nhúng sẵn, chơi offline
                     không cần mạng)
  logo.jpg         188.156 byte — logo game hiện ở menu
                     chính
  README.txt       file này — hướng dẫn đóng gói

LƯU Ý: KHÔNG đổi tên file, KHÔNG bỏ file vào thư mục con.
Game nạp three.module.js và logo.jpg bằng đường dẫn tương đối
cùng thư mục với index.html.

--------------------------------------------------------------------
2) VIỆC CỦA AISTUDIO — CHỈ 3 VIỆC, KHÔNG LÀM THÊM
--------------------------------------------------------------------
Aistudio chỉ làm đúng 3 việc: (1) bọc game web trong vỏ WebView
nạp index.html cục bộ; (2) gắn thanh toán Play Billing khớp
Play Console; (3) gắn AdMob bằng mã thật bên dưới. KHÔNG sửa
index.html, KHÔNG thêm tính năng native nào khác.

Dán lần lượt 4 đoạn lệnh sau vào aistudio (mỗi đoạn một lần,
chờ aistudio làm xong mới dán đoạn tiếp theo).

====================================================================
LỆNH 1 — VỎ APP WEBVIEW + CẤU HÌNH BUILD CHUẨN
====================================================================
Tạo app Android hiển thị game web cục bộ. Yêu cầu bắt buộc:

- Tên app: "Xe Săn Bão - Tornado Intercept". Package name:
  com.aistudio.tornadointercept.
- Màn hình chính là WebView nạp file index.html trong thư mục
  assets của app (đặt index.html, three.module.js, logo.jpg vào
  assets). Dùng WebViewAssetLoader để nạp qua
  https://appassets.androidplatform.net/assets/index.html, hoặc
  bật allowFileAccess + allowFileAccessFromFileURLs +
  allowUniversalAccessFromFileURLs nếu nạp bằng file://.
  Game dùng ES module + import map nên cách nạp phải cho phép
  module cục bộ chạy được.
- Bật JavaScript, DOM storage (localStorage), và giữ màn hình
  luôn sáng khi chơi (FLAG_KEEP_SCREEN_ON). Hỗ trợ cả màn hình
  dọc và ngang, không khóa hướng.
- compileSdk và targetSdk = bản ổn định mới nhất (35 trở lên),
  minSdk 24. Kotlin bản hiện hành.
- Bật R8 ngay từ bản build đầu tiên: minifyEnabled true,
  shrinkResources true, full R8 mode. Thêm keep rules sau vào
  proguard-rules.pro:
    -keepclassmembers class * { @android.webkit.JavascriptInterface <methods>; }
    -keep class com.android.billingclient.** { *; }
    -keep class com.google.android.gms.ads.** { *; }
  (Giữ nguyên các lớp cầu nối AndroidBilling và AndroidAds.)
- Dùng phiên bản thư viện hiện hành: Play Billing billing-ktx
  bản 7.x/8.x mới nhất, Google Mobile Ads SDK mới nhất,
  AndroidX fragment/appcompat/webkit bản hiện hành (tuyệt đối
  không ghim androidx.fragment 1.1.0 hay bản cũ tương tự).
- Thư viện native phải đạt căn chỉnh trang 16 KB theo yêu cầu
  của Google Play (dùng SDK/thư viện đã tuân thủ sẵn).
- Không dùng API đã deprecated. Không sửa file index.html.

====================================================================
LỆNH 2 — THANH TOÁN PLAY BILLING (BÁN XE 99.000đ)
====================================================================
Gắn thanh toán Google Play Billing cho game. Yêu cầu bắt buộc:

- Dùng Play Billing Library (billing-ktx) bản mới nhất. Tạo
  lớp BillingManager, đăng ký JavascriptInterface với tên
  ĐÚNG "AndroidBilling" cho WebView. Game gọi 3 hàm sau, tên
  hàm phải khớp từng ký tự:
    purchase(productId: String)
    restorePurchases()
    queryPurchases(): String
  queryPurchases() trả về chuỗi JSON dạng mảng các mã sản
  phẩm đã sở hữu, ví dụ: ["tornado_vehicle_tiv2"]
- Sau khi mua thành công và đã acknowledge giao dịch, gọi
  JavaScript trong WebView:
    window.onPurchaseSuccess(productId)
  Khi kiểm tra sở hữu (mở app / khôi phục), gọi:
    window.onPurchaseStatus(productId, true)
  cho từng sản phẩm đang sở hữu.
- 12 sản phẩm bán xe, tất cả là mua một lần (non-consumable),
  giá 99.000đ. Mã sản phẩm phải khớp Play Console TỪNG KÝ TỰ,
  không đổi chữ hoa/thường, không thêm tiền tố:
    tornado_vehicle_tiv2
    tornado_vehicle_dominator3
    tornado_vehicle_shark3
    tornado_vehicle_dow
    tornado_vehicle_cow
    tornado_vehicle_tiv1
    tornado_vehicle_dominator2
    tornado_vehicle_dominator4
    tornado_vehicle_subanator
    tornado_vehicle_titus
    tornado_vehicle_raxpol
    tornado_vehicle_mesonet
- Mọi giao dịch mua thành công phải acknowledge; sản phẩm đã
  sở hữu thì không bán lại. Không sửa file index.html.

Kiểm tra mở khóa (bắt buộc trước khi phát hành):
  1. Thêm Gmail của người test vào Play Console > Cài đặt >
     Kiểm tra giấy phép (license testers).
  2. Cài bản Internal testing, mở gara, mua 1 xe bằng thẻ test
     "always approves" -> xe phải mở khóa ngay trong game.
  3. Gỡ app, cài lại -> xe đã mua phải tự mở khóa khi mở app
     (game tự gọi queryPurchases).
  4. Bấm nút "Khôi phục mua hàng" trong gara -> vẫn mở khóa.
  Cả 4 bước đạt mới được đưa lên Production.

====================================================================
LỆNH 3 — QUẢNG CÁO ADMOB (MÃ THẬT)
====================================================================
Gắn Google AdMob cho game bằng mã thật sau:
  App ID:            ca-app-pub-3785297962335569~4451185080
  Quảng cáo có thưởng: ca-app-pub-3785297962335569/9432883174
  Quảng cáo trung gian: ca-app-pub-3785297962335569/5572695060
  Biểu ngữ (banner):  ca-app-pub-3785297962335569/9489382639
Tên app trên AdMob: "XE SĂN BÃO - TORNADO INTERCEPT".

Yêu cầu bắt buộc:
- Khai báo App ID trong AndroidManifest (meta-data
  com.google.android.gms.ads.APPLICATION_ID), khởi tạo Mobile
  Ads SDK khi app mở.
- Banner: dùng adaptive banner, đặt trong vùng chứa riêng ở
  ĐÁY màn hình theo bố cục dọc (WebView nằm phía trên vùng
  banner, banner KHÔNG BAO GIỜ đè lên nút bấm của game).
  Banner chỉ hiện khi game gọi showBanner() (các màn hình
  menu), ẩn khi game gọi hideBanner() (đang chơi).
- Quảng cáo có thưởng và trung gian: tải trước (preload) khi
  app mở, sau mỗi lần hiện xong thì tải lại cái mới.
- Đăng ký JavascriptInterface tên ĐÚNG "AndroidAds" với các
  hàm game gọi, khớp từng ký tự:
    showRewarded(rewardType: String)
    showInterstitial()
    showBanner()
    hideBanner()
    isReady(rewardType: String): Boolean
  rewardType nhận các giá trị: "trial", "bonus", "revive",
  "interstitial".
- Gọi ngược về JavaScript trong WebView:
    window.onAdReward(rewardType)   — người dùng xem hết
      quảng cáo có thưởng, game cấp thưởng theo rewardType
    window.onAdClosed(rewardType)   — quảng cáo đóng
    window.onAdFailed(rewardType, reason) — quảng cáo lỗi
- Bản debug/test dùng mã quảng cáo test của Google (App ID
  ca-app-pub-3940256099942544~3347511713; có thưởng
  ca-app-pub-3940256099942544/5224354917; trung gian
  ca-app-pub-3940256099942544/1033173712; banner
  ca-app-pub-3940256099942544/6300978111). Bản phát hành
  (release) dùng mã thật ở trên. Không sửa file index.html.

====================================================================
LỆNH 4 — BUILD BẢN PHÁT HÀNH (AAB)
====================================================================
Build bản phát hành: tăng versionCode lên 1 so với bản trước,
versionName "1.0", giữ nguyên package name và chữ ký, giữ
nguyên keep rules R8 ở Lệnh 1, xuất file AAB (Android App
Bundle) để tải lên Play Console. Trước khi xuất, kiểm tra lại:
nút mua xe mở bảng thanh toán, quảng cáo test hiện được ở bản
debug, game chơi offline được.

--------------------------------------------------------------------
3) CẢNH BÁO ĐÃ NÉ (từ lần tải app Ôn Thi)
--------------------------------------------------------------------
  Cảnh báo cũ: "DEX code optimization below threshold /
  Obfuscation 0%" -> Đã né bằng: R8 bật ngay từ build đầu
  (minifyEnabled + shrinkResources + full R8 mode) ở Lệnh 1.
  Cảnh báo cũ: "androidx.fragment:fragment 1.1.0 outdated" ->
  Đã né bằng: yêu cầu thư viện AndroidX hiện hành, cấm ghim
  bản cũ, ở Lệnh 1.
  Rủi ro: bật R8 mà thiếu keep rules sẽ làm nút mua/quảng cáo
  chết -> Đã né bằng: keep rules cho @JavascriptInterface,
  billingclient và ads ở Lệnh 1.
  Rủi ro: thư viện native không đạt căn chỉnh 16 KB -> Đã né
  bằng: yêu cầu SDK/thư viện đã tuân thủ 16 KB ở Lệnh 1.
  Rủi ro: mất asset khi tải GitHub -> Đã né bằng: file phẳng
  + bảng đối chiếu ở mục 1.
  Rủi ro: mua xong không mở khóa -> Đã né bằng: hợp đồng cầu
  nối khớp từng ký tự + 4 bước test mua ở Lệnh 2.

--------------------------------------------------------------------
4) CHECKLIST PLAY CONSOLE (làm theo thứ tự)
--------------------------------------------------------------------
[ ] Tạo app mới: tên "Xe Săn Bão - Tornado Intercept", ngôn
    ngữ mặc định Tiếng Việt, loại: Trò chơi, miễn phí.
[ ] Tải AAB lên bản Internal testing trước (chưa lên
    Production vội).
[ ] Tạo 12 sản phẩm trong ứng dụng (mua một lần), giá
    99.000đ, mã + tên + mô tả theo bảng ở mục 5. Bấm Kích
    hoạt từng sản phẩm. Phạm vi bán: chọn Việt Nam (hoặc mọi
    khu vực tùy ý; giá VND 99.000 áp cho Việt Nam).
[ ] Thêm Gmail test vào Kiểm tra giấy phép; làm đủ 4 bước
    test mua ở Lệnh 2 (mua -> mở khóa -> gỡ cài lại tự mở
    khóa -> khôi phục). Đạt hết mới đi tiếp.
[ ] Điền trang cửa hàng (mục 6), tải icon + ảnh bìa + ảnh
    chụp màn hình trong thư mục store của gói này.
[ ] Khai báo An toàn dữ liệu (Data safety): game tự thân
    không thu thập dữ liệu cá nhân; SDK quảng cáo AdMob có
    thu thập mã định danh thiết bị phục vụ quảng cáo — khai
    theo hướng dẫn của Google cho AdMob (Device or other IDs:
    thu thập + chia sẻ cho mục đích quảng cáo; dữ liệu được
    mã hóa khi truyền). Khai có quảng cáo và có mua hàng
    trong ứng dụng.
[ ] Trả lời bảng phân loại nội dung (game lái xe săn bão,
    không máu me; trả lời trung thực theo nội dung game).
[ ] Thêm URL chính sách quyền riêng tư (bắt buộc; dùng trang
    chính sách đã có của app Ôn Thi hoặc tạo trang riêng nêu
    rõ game dùng AdMob + Play Billing).
[ ] Sau khi app được duyệt/phát hành: vào AdMob liên kết app
    Play (app AdMob đang hiện "Yêu cầu xem xét" — liên kết
    xong mới hết trạng thái này), và đăng file app-ads.txt
    ở thư mục gốc trang web của nhà phát triển với dòng:
      google.com, pub-3785297962335569, DIRECT, f08c47fec0942fa0
    để quảng cáo lấp đầy (fill) tốt hơn.
[ ] Chuyển bản Internal testing lên Production khi mọi mục
    trên đã đạt.

--------------------------------------------------------------------
5) BẢNG 12 SẢN PHẨM (điền vào Play Console)
--------------------------------------------------------------------
Giá tất cả: 99.000đ. Loại: mua một lần (non-consumable).

1. Mã: tornado_vehicle_tiv2
   Tên: TIV 2 — Xe chặn bão hạng nặng
   Mô tả: Mở khóa TIV 2: giáp 140%, chống gió 160%, gai neo
   thủy lực cắm đất bám chặt khi áp sát lốc xoáy. Mua một
   lần, dùng trọn đời, không thu phí hằng tháng.

2. Mã: tornado_vehicle_dominator3
   Tên: SRV Dominator 3 — Giáp thép 150%
   Mô tả: Mở khóa SRV Dominator 3: giáp 150%, chống gió
   140%, tời trước và gai neo vàng. Xe cân bằng cho mọi cấp
   độ bão. Mua một lần, dùng trọn đời.

3. Mã: tornado_vehicle_shark3
   Tên: Shark-3 — Hàm cá mập tốc độ
   Mô tả: Mở khóa Shark-3 Interceptor: tốc độ 120%, quét
   nhanh 120%, cánh quạt đo gió lớn. Nhanh và hung dữ như cá
   mập săn bão. Mua một lần, dùng trọn đời.

4. Mã: tornado_vehicle_dow
   Tên: DOW — Xe radar quét xa
   Mô tả: Mở khóa DOW (Doppler on Wheels): tầm quét 150%,
   quét nhanh 135%, tháp radar bạc quay. Quét bão từ xa an
   toàn. Mua một lần, dùng trọn đời.

5. Mã: tornado_vehicle_cow
   Tên: COW — Đĩa radar khổng lồ
   Mô tả: Mở khóa COW (C-band on Wheels): tầm quét 170%,
   quét nhanh 150% — mạnh nhất game về radar. Đầu kéo chở
   đĩa radar khổng lồ. Mua một lần, dùng trọn đời.

6. Mã: tornado_vehicle_tiv1
   Tên: TIV 1 — Huyền thoại 2003
   Mô tả: Mở khóa TIV 1: chiếc xe chặn bão đầu tiên của
   Sean Casey, tháp vòm kính IMAX, chống gió 130%. Mua một
   lần, dùng trọn đời.

7. Mã: tornado_vehicle_dominator2
   Tên: SRV Dominator 2 — Gai neo đầu tiên
   Mô tả: Mở khóa SRV Dominator 2: giáp 120%, chống gió
   130%, thế hệ đầu tiên có gai neo chống bão. Mua một lần,
   dùng trọn đời.

8. Mã: tornado_vehicle_dominator4
   Tên: Dominator 4 — Giáp 160%
   Mô tả: Mở khóa Dominator 4: giáp 160%, chống gió 150%,
   cột cảm biến hiện đại. Bền bỉ trước bão EF4–EF5. Mua một
   lần, dùng trọn đời.

9. Mã: tornado_vehicle_subanator
   Tên: Subanator — Xe quay phim tốc độ
   Mô tả: Mở khóa Subanator: xe quay phim của Sean Casey,
   tốc độ 140%, quét 115%. Nhẹ, nhanh, linh hoạt. Mua một
   lần, dùng trọn đời.

10. Mã: tornado_vehicle_titus
    Tên: Titus — Xe tăng săn bão
    Mô tả: Mở khóa Titus: giáp 170%, chống gió 170% — xe
    bền nhất game, tay neo hạng nặng. Thách thức cả bão EF5.
    Mua một lần, dùng trọn đời.

11. Mã: tornado_vehicle_raxpol
    Tên: RaXPol — Radar mảng pha
    Mô tả: Mở khóa RaXPol: tầm quét 160%, quét nhanh 145%,
    tấm radar mảng pha quay của Đại học Oklahoma. Mua một
    lần, dùng trọn đời.

12. Mã: tornado_vehicle_mesonet
    Tên: Mobile Mesonet — Thả đầu dò siêu tốc
    Mô tả: Mở khóa Mobile Mesonet: tốc độ 150%, hồi đầu dò
    chỉ 40% thời gian. Thả đầu dò liên tục ghi điểm. Mua một
    lần, dùng trọn đời.

--------------------------------------------------------------------
6) NỘI DUNG TRANG CỬA HÀNG
--------------------------------------------------------------------
Tiêu đề: Xe Săn Bão - Tornado Intercept
Mô tả ngắn (dưới 80 ký tự):
  Lái xe bọc thép chặn lốc xoáy EF1–EF5, quét radar, thả đầu
  dò, sống sót!
Mô tả đầy đủ:
  XE SĂN BÃO - TORNADO INTERCEPT

  Lái xe bọc thép lao thẳng vào lốc xoáy! Quét radar thu thập
  điểm dữ liệu, thả đầu dò vào đường đi của bão, cắm gai neo
  bám đất khi gió giật — và sống sót trước mảnh vỡ bay.

  13 XE SĂN BÃO HUYỀN THOẠI
  TIV 1, TIV 2, SRV Dominator 1–4, DOW, COW, RaXPol, Titus,
  Shark-3, Subanator, Mobile Mesonet — mỗi xe chỉ số riêng:
  tốc độ, giáp, tầm quét, chống gió. Chọn đúng xe cho đúng
  cơn bão!

  10 LEVEL + KỊCH BẢN LEBANON 2013
  Từ EF1 hiền lành tới EF5 hủy diệt, xoáy phụ quét trúng là
  hư hỏng nhảy vọt. Tái hiện cơn bão EF3 Lebanon, Kansas
  27/5/2013 mà TIV 2 từng lao vào tâm bão!

  GÓC QUAY IMAX TRONG VÒM KÍNH
  Chuyển camera vào tháp pháo, xoay góc nhìn, nghe mưa bụi
  đập kính giữa tâm bão.

  THẾ GIỚI ĐÔNG ĐÚC
  7 xe AI đồng đội săn bão cùng bạn — bấm còi "ting ting"
  là xe bạn nhường đường!

  Song ngữ Việt/Anh, giọng chúc mừng tiếng Anh, chơi offline
  mọi lúc. Xe mở khóa mua một lần, dùng trọn đời.

Ảnh trang cửa hàng (trong thư mục store của gói):
  icon-512.png                 — biểu tượng app 512×512
  feature-graphic-1024x500.png — ảnh bìa 1024×500
  phone-1-menu.png             — menu chính có logo
  phone-2-garage.png           — gara chọn xe
  phone-3-gameplay.png         — đang săn bão
  phone-4-levels.png           — chọn level + đề xuất xe

--------------------------------------------------------------------
7) XỬ LÝ LỖI KHÔNG MỞ KHÓA (nếu gặp)
--------------------------------------------------------------------
- Bảng thanh toán mở được nhưng xe không mở khóa: kiểm tra
  (a) tên hàm gọi ngược window.onPurchaseSuccess đúng từng
  ký tự; (b) keep rules R8 còn nguyên (thiếu keep rules là
  hàm cầu nối bị R8 đổi tên); (c) sản phẩm đã bấm Kích hoạt
  trên Play Console; (d) mã sản phẩm trong app khớp mã trên
  Play Console từng ký tự.
- Mua xong gỡ app cài lại không tự mở: kiểm tra
  queryPurchases() có trả chuỗi JSON các mã đã sở hữu khi mở
  app không.
- Cách kiểm chứng đúng: tài khoản kiểm thử giấy phép + thẻ
  test "always approves", làm đủ 4 bước ở Lệnh 2.

--------------------------------------------------------------------
8) NÂNG CẤP PHIÊN BẢN SAU
--------------------------------------------------------------------
- Nguồn sự thật là repo GitHub này. Cập nhật game = sửa các
  file phẳng -> đẩy (push) lên repo -> dán lệnh nâng cấp sau
  vào aistudio:
    "Cập nhật app từ repo mới nhất: tăng versionCode lên 1,
    versionName tăng theo (1.1, 1.2...), giữ nguyên package
    name, chữ ký và keep rules R8, giữ nguyên cầu nối
    AndroidBilling và AndroidAds cùng mã sản phẩm và mã
    quảng cáo. Build AAB mới. Không sửa index.html."
- Sau khi build bản mới, test lại mở khóa bằng tài khoản
  kiểm thử giấy phép (mua -> mở khóa -> cài lại tự mở ->
  khôi phục) và quảng cáo test trước khi tải lên Play.
- Xe đã mua không mất khi nâng cấp: Google Play lưu hồ sơ
  mua, game tự kiểm tra queryPurchases mỗi lần mở app. Tiến
  trình chơi (level, sao, điểm) nằm trong localStorage của
  WebView — giữ nguyên khi cập nhật cùng package + chữ ký.
- TUYỆT ĐỐI không đổi mã sản phẩm sau khi đã phát hành. Thêm
  xe mới = tạo mã sản phẩm mới, mã cũ giữ nguyên.
- Đánh số phiên bản: versionName 1.0, 1.1, 1.2...;
  versionCode tăng 1 mỗi lần tải lên Play Console.
====================================================================
