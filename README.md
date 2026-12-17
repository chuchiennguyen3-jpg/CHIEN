# CHIEN
CHIEN

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AZURE PARFUM - Thế giới nước hoa</title>
</head>
<body>

<!-- 01. THANH THÔNG BÁO -->
<div class="announcement">
    CHÀO MỪNG BẠN ĐẾN VỚI AZURE PARFUM
</div>

<!-- 02. HEADER VÀ MENU -->
<header class="header">
    <div class="container header-content">
        <a href="btap.html" class="logo">AZURE PARFUM</a>

        <nav class="navbar">
           <a href="btap.html">Trang chủ</a>
    <a href="btap.html#san-pham">Sản phẩm</a>
    <a href="btap.html#gioi-thieu">Giới thiệu</a>
    <a href="bai-seo.html">Thông tin</a>
    <a href="btap.html#gio-hang">Giỏ hàng</a>
        </nav>
    </div>
</header>

<!-- 04. BANNER -->
<section id="dau-trang" class="hero">
    <div class="hero-content">
        <p class="hero-subtitle">THE ART OF PERFUME</p>
        <h1>KHÁM PHÁ THẾ GIỚI HƯƠNG THƠM</h1>
        <p>
            Khám phá những mùi hương độc đáo,
            thể hiện phong cách riêng của bạn.
        </p>
        <a href="btap.html#san-pham" class="primary-link">
            KHÁM PHÁ NGAY
        </a>
    </div>
</section>

<!-- 05. LỢI ÍCH -->
<section class="benefits">
    <div class="container benefits-grid">
        <div class="benefit-card">
            <h3>CHÍNH HÃNG</h3>
            <p>Sản phẩm được tuyển chọn kỹ lưỡng.</p>
        </div>

        <div class="benefit-card">
            <h3>GIAO HÀNG</h3>
            <p>Hỗ trợ giao hàng trên toàn quốc.</p>
        </div>

        <div class="benefit-card">
            <h3>TƯ VẤN</h3>
            <p>Hỗ trợ lựa chọn mùi hương phù hợp.</p>
        </div>
    </div>
</section>

<!-- 06. SẢN PHẨM -->
<section id="san-pham" class="products-section">
    <div class="container">
        <div class="section-heading">
            <p>OUR COLLECTION</p>
            <h2>BỘ SƯU TẬP NƯỚC HOA</h2>
            <span>Khám phá những hương thơm đặc biệt</span>
        </div>

        <div class="product-list">

            <div class="product-card">
                <img
                    src="https://i.pinimg.com/736x/c0/27/a5/c027a529f5ea0bd1a7e8b0751fae0925.jpg"
                    alt="Seduction Ice">

                <h3>SEDUCTION ICE</h3>
                <p>Nam tính - Mạnh mẽ - Bí ẩn</p>
                <strong>1.500.000 VNĐ</strong>

                <button onclick="addToCart('SEDUCTION ICE',1500000)">
                    Thêm vào giỏ hàng
                </button>
            </div>

            <div class="product-card">
                <img
                    src="https://i.pinimg.com/736x/d7/fb/cf/d7fbcf2df70d56a56a6a4f9e8609dacf.jpg"
                    alt="Scandal">

                <h3>SCANDAL</h3>
                <p>Thanh lịch - Ngọt ngào - Quyến rũ</p>
                <strong>1.200.000 VNĐ</strong>

                <button onclick="addToCart('SCANDAL',1200000)">
                    Thêm vào giỏ hàng
                </button>
            </div>

            <div class="product-card">
                <img
                    src="https://i.pinimg.com/736x/f4/4c/7f/f44c7f6916c91006870bec4b9c84cf75.jpg"
                    alt="Sauvage">

                <h3>SAUVAGE</h3>
                <p>Tươi mát - Tự do - Năng động</p>
                <strong>800.000 VNĐ</strong>

                <button onclick="addToCart('SAUVAGE',800000)">
                    Thêm vào giỏ hàng
                </button>
            </div>

        </div>
    </div>
</section>

<!-- 07. GIỚI THIỆU THƯƠNG HIỆU -->
<section id="gioi-thieu" class="about-section">
    <div class="container about-content">
        <p class="section-label">ABOUT AZURE PARFUM</p>
        <h2>VỀ AZURE PARFUM</h2>
         <p>
                AZURE PARFUM mang đến thế giới nước hoa
                với những mùi hương tinh tế và độc đáo.
            </p>
        <p>
            Chúng tôi mong muốn giúp mỗi khách hàng
            tìm được hương thơm thể hiện cá tính riêng.
        </p>
    </div>
</section>

<!-- 08. BẢNG THÔNG TIN -->
<section class="information-section">
    <div class="container">
        <h2>THÔNG TIN SẢN PHẨM</h2>

        <table class="spec-table">
            <caption>Bảng thông tin nước hoa</caption>

            <thead>
                <tr>
                    <th scope="col">Thông tin</th>
                    <th scope="col">Chi tiết</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>Thương hiệu</td>
                    <td>AZURE PARFUM</td>
                </tr>
                <tr>
                    <td>Danh mục</td>
                    <td>Nước hoa</td>
                </tr>
                <tr>
                    <td>Đối tượng</td>
                    <td>Nam và nữ</td>
                </tr>
                <tr>
                    <td>Phạm vi giao hàng</td>
                    <td>Toàn quốc</td>
                </tr>
            </tbody>
        </table>
    </div>
</section>

<!-- 09. GIỎ HÀNG -->
<section id="gio-hang" class="cart-section">
    <div class="container">
        <h2>GIỎ HÀNG CỦA BẠN</h2>

        <p>
            Số lượng sản phẩm:
            <span id="cart-count">0</span>
        </p>

        <div id="cart-items">
            <p class="empty-cart">Giỏ hàng đang trống.</p>
        </div>

        <div class="cart-total">
            Tổng tiền:
            <strong id="cart-total">0đ</strong>
        </div>
    </div>
</section>

<!-- 10. ĐẶT HÀNG -->
<section id="dat-hang" class="order-section">
    <div class="container">
        <h2>THÔNG TIN ĐẶT HÀNG</h2>

        <form id="order-form" onsubmit="submitOrder(event)">

            <label for="fullname">Họ và tên *</label>
            <input
                type="text"
                id="fullname"
                placeholder="Nhập họ và tên"
                required>

            <label for="phone">Số điện thoại *</label>
            <input
                type="tel"
                id="phone"
                placeholder="Nhập số điện thoại"
                required>

            <label for="address">Địa chỉ *</label>
            <textarea
                id="address"
                placeholder="Nhập địa chỉ nhận hàng"
                required></textarea>

            <button type="submit" class="submit-button">
                GỬI THÔNG TIN ĐẶT HÀNG
            </button>

            <p id="form-status"></p>
        </form>

        <div class="policy">
            <h3>CHÍNH SÁCH HỖ TRỢ</h3>
            <ul>
                <li>Hỗ trợ tư vấn sản phẩm.</li>
                <li>Hỗ trợ thông tin đơn hàng.</li>
                <li>Hỗ trợ khách hàng khi cần thiết.</li>
            </ul>
        </div>
    </div>
</section>

<!-- BIỂU TƯỢNG CHĂM SÓC KHÁCH HÀNG -->
<div class="social-cskh">

    <a href="https://zalo.me/0377296414"
       class="social-icon zalo"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="Liên hệ Zalo">
        Zalo
    </a>
    <a href="https://t.me/chien123w"
       class="social-icon telegram"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="Liên hệ Telegram">
        ➤
    </a>

</div>

<!-- 11. FOOTER -->
<footer class="footer">
    <div class="container footer-content">

        <div class="footer-column">
            <h2>THÔNG TIN SẢN PHẨM</h2>

            <a href="#gioi-thieu">Giới thiệu</a>
            <a href="#bao-hanh">Chính sách bảo hành</a>
            <a href="#doi-tra">Chính sách đổi trả</a>
            <a href="#van-chuyen">Chính sách vận chuyển</a>
        </div>

        <div class="footer-column" id="lien-he">
            <h2>LIÊN HỆ</h2>

            <p>Địa chỉ: 75 Nguyễn Thực, Thư Lâm, Hà Nội</p>

            <p>
                Số điện thoại: 0377296414 
            </p>

            <p>
                Email: chiennguyen123a@gmail.com
                  
            </p>

            <p>Chủ cửa hàng: AZURE PARFUM</p>
        </div>

    </div>

    <div class="footer-bottom">
        2026 AZURE PARFUM. All rights reserved.
    </div>
</footer>
<!-- 12. CSS - TRANG TRÍ WEBSITE -->
<style>
/* 13. THIẾT LẬP CHUNG */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    color: #102b4e;
    background-color: #ffffff;
    line-height: 1.6;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: auto;
}

/* 14. THANH THÔNG BÁO */
.announcement {
    background-color: #102b4e;
    color: white;
    text-align: center;
    padding: 10px;
    font-size: 13px;
    letter-spacing: 2px;
}

/* 15. HEADER VÀ MENU */
.header {
    background-color: white;
    padding: 20px 0;
    border-bottom: 1px solid #eeeeee;
}

.header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

.logo {
    color: #102b4e;
    font-size: 25px;
    font-weight: bold;
    text-decoration: none;
    letter-spacing: 2px;
}

.navbar {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

.navbar a {
    color: #102b4e;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
}

.navbar a:hover {
    color: #b99a62;
}

/* 16. LIÊN HỆ */
.contact-section {
    background-color: #f5f8fb;
    padding: 25px 0;
    text-align: center;
    border-bottom: 1px solid #e5eaf0;
}

.contact-section h2 {
    color: #102b4e;
    margin-bottom: 10px;
}

.contact-section p {
    margin: 5px 0;
}

.contact-section a {
    color: #1d4e78;
    text-decoration: none;
}

.contact-section a:hover {
    color: #b99a62;
    text-decoration: underline;
}

/* 17. BANNER */
.hero {
    min-height: 500px;
    background:
        linear-gradient(
            rgba(10, 30, 55, 0.65),
            rgba(10, 30, 55, 0.65)
        ),
        url("https://images.unsplash.com/photo-1592945403244-b3fbafd7f539?w=1600")
        center/cover;

    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
    padding: 40px 20px;
}

.hero-content {
    max-width: 750px;
}

.hero h1 {
    font-size: 42px;
    margin: 15px 0;
}

.hero-subtitle {
    color: #d8bd8b;
    letter-spacing: 4px;
}

/* 18. NÚT KHÁM PHÁ */
.primary-link {
    display: inline-block;
    background-color: #b99a62;
    color: white;
    padding: 12px 25px;
    border-radius: 5px;
    text-decoration: none;
    margin-top: 20px;
    font-weight: bold;
}

.primary-link:hover {
    background-color: #987a46;
}

/* 19. LỢI ÍCH */
.benefits {
    background-color: #f5f8fb;
    padding: 50px 0;
}

.benefits-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.benefit-card {
    background-color: white;
    text-align: center;
    padding: 30px 20px;
    border-radius: 10px;
    border: 1px solid #eeeeee;
}

.benefit-card h3 {
    color: #b99a62;
    margin-bottom: 10px;
}

/* 20. TIÊU ĐỀ */
.section-heading {
    text-align: center;
    margin-bottom: 40px;
}

.section-heading p,
.section-label {
    color: #b99a62;
    letter-spacing: 3px;
    font-weight: bold;
}

.section-heading h2,
.about-content h2 {
    color: #102b4e;
    font-size: 30px;
    margin: 10px 0;
}

/* 21. KHU VỰC SẢN PHẨM */
.products-section {
    padding: 70px 0;
    background-color: white;
}

.product-list {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
}

/* 22. THẺ SẢN PHẨM */
.product-card {
    text-align: center;
    background-color: #ffffff;
    border: 1px solid #e5eaf0;
    border-radius: 10px;
    padding: 20px;
    transition: 0.3s;
}

.product-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}
.product-card img {
    width: 100%;
    max-height: 350px;
    max-width: 350px;
    height: 100%;
    object-fit: contain;
    border-radius: 1px;
    background-color: white;
     margin: auto;
}

/* 23. NỘI DUNG SẢN PHẨM */
.product-card h3 {
    color: #102b4e;
    margin: 15px 0 5px;
}

.product-card p {
    color: #777777;
    margin-bottom: 10px;
}

.product-card strong {
    display: block;
    color: #b99a62;
    font-size: 19px;
    margin-bottom: 15px;
}

/* 24. NÚT SẢN PHẨM */
button {
    display: inline-block;
    background-color: #a53229;
    color: white;
    padding: 12px 20px;
    border: 0;
    border-radius: 8px;
    cursor: pointer;
}

button:hover {
    background-color: #81251e;
}

/* 25. GIỚI THIỆU */
.about-section {
    background-color: #f5f8fb;
    padding: 70px 0;
}

.about-content {
    max-width: 900px;
    text-align: center;
}

.about-content p {
    margin: 15px 0;
    color: #555555;
}

/* 26. BẢNG THÔNG TIN */
.information-section {
    padding: 60px 0;
}

.information-section h2 {
    text-align: center;
    margin-bottom: 25px;
}

.spec-table {
    width: 100%;
    border-collapse: collapse;
}

.spec-table caption {
    padding: 10px;
    font-weight: bold;
}

.spec-table th,
.spec-table td {
    border: 1px solid #dddddd;
    padding: 14px;
    text-align: left;
}

.spec-table th {
    background-color: #102b4e;
    color: white;
}

.spec-table tr:nth-child(even) {
    background-color: #f5f8fb;
}

/* 27. GIỎ HÀNG */
.cart-section {
    background-color: #f5f8fb;
    padding: 60px 0;
}

.cart-section h2 {
    margin-bottom: 20px;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: white;
    padding: 15px;
    margin: 10px 0;
    border-radius: 8px;
}

.cart-remove {
    background-color: #a53229;
}

.cart-total {
    text-align: right;
    margin-top: 20px;
    font-size: 20px;
}

.empty-cart {
    color: #777777;
    padding: 15px 0;
}

/* 28. ĐẶT HÀNG */
.order-section {
    padding: 60px 0;
}

.order-section h2 {
    text-align: center;
    margin-bottom: 30px;
}

#order-form {
    max-width: 650px;
    margin: auto;
}

#order-form label {
    display: block;
    margin: 15px 0 5px;
    font-weight: bold;
}

#order-form input,
#order-form textarea {
    width: 100%;
    padding: 13px;
    border: 1px solid #cccccc;
    border-radius: 6px;
    font-size: 15px;
}

#order-form textarea {
    min-height: 110px;
    resize: vertical;
}

.submit-button {
    width: 100%;
    margin-top: 20px;
}

#form-status {
    margin-top: 15px;
    color: #1d6b43;
}

/* 29. CHÍNH SÁCH */
.policy {
    margin-top: 35px;
    padding: 25px;
    background-color: #f5f8fb;
    border-radius: 8px;
}

.policy h3 {
    margin-bottom: 10px;
}

/* 30. FOOTER */

.footer {
    background-color: #102b4e;
    color: white;
    padding: 45px 0 20px;
}

.footer-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
}

.footer-column h2 {
    color: #d8bd8b;
    font-size: 20px;
    margin-bottom: 20px;
}

.footer-column a {
    display: block;
    color: white;
    text-decoration: none;
    margin: 10px 0;
}

.footer-column a:hover {
    color: #d8bd8b;
}

.footer-column p {
    margin: 10px 0;
}

.footer-bottom {
    text-align: center;
    border-top: 1px solid #53677f;
    margin-top: 35px;
    padding-top: 20px;
}

@media (max-width: 768px) {
    .footer-content {
        grid-template-columns: 1fr;
        gap: 30px;
    }
}
/* 31. GIAO DIỆN ĐIỆN THOẠI */
@media (max-width: 768px) {
    .header-content {
        flex-direction: column;
        gap: 15px;
    }

    .navbar {
        justify-content: center;
        gap: 12px;
    }

    .hero h1 {
        font-size: 28px;
    }

    .benefits-grid,
    .product-list {
        grid-template-columns: 1fr;
    }

    .product-card img {
        height: 300px;
    }

    .spec-table th,
    .spec-table td {
        padding: 9px;
    }
}
</style>
<style>
/* CSS CŨ CỦA WEBSITE */


/* BIỂU TƯỢNG CHĂM SÓC KHÁCH HÀNG */
.social-cskh {
    position: fixed;
    right: 20px;
    bottom: 25px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    z-index: 9999;
}

.social-icon {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: 18px;
    font-weight: bold;
    text-decoration: none;
    box-shadow: 0 3px 10px rgba(0,0,0,0.2);
    transition: 0.3s;
}

.social-icon:hover {
    transform: scale(1.12);
}

.zalo {
    background: #008fe5;
    font-size: 14px;
}

.facebook {
    background: #1877f2;
    font-size: 27px;
}

.telegram {
    background: #229ed9;
    font-size: 23px;
}
</style>

<!-- 32. JAVASCRIPT - GIỎ HÀNG -->
<script>
let cart = [];

function formatMoney(number) {
    return number.toLocaleString("vi-VN") + "đ";
}

function addToCart(name, price) {
    let product = cart.find(item => item.name === name);

    if (product) {
        product.quantity++;
    } else {
        cart.push({
            name: name,
            price: price,
            quantity: 1
        });
    }

    updateCart();
    alert(name + " đã được thêm vào giỏ hàng!");
}

function updateCart() {
    let cartItems = document.getElementById("cart-items");
    let cartCount = document.getElementById("cart-count");
    let cartTotal = document.getElementById("cart-total");

    let totalQuantity = 0;
    let totalMoney = 0;

    cartItems.innerHTML = "";

    if (cart.length === 0) {
        cartItems.innerHTML =
            '<p class="empty-cart">Giỏ hàng đang trống.</p>';
    }

    cart.forEach((item, index) => {
        totalQuantity += item.quantity;
        totalMoney += item.price * item.quantity;

        cartItems.innerHTML += `
            <div class="cart-item">
                <div>
                    <strong>${item.name}</strong>
                    <p>
                        ${formatMoney(item.price)}
                        × ${item.quantity}
                    </p>
                </div>

                <button onclick="removeFromCart(${index})">
                    Xóa
                </button>
            </div>
        `;
    });

    cartCount.textContent = totalQuantity;
    cartTotal.textContent = formatMoney(totalMoney);
}

// 33. XÓA SẢN PHẨM
function removeFromCart(index) {
    cart.splice(index, 1);
    updateCart();
}

// 34. XỬ LÝ FORM ĐẶT HÀNG
function submitOrder(event) {
    event.preventDefault();

    let fullname = document.getElementById("fullname").value;
    let phone = document.getElementById("phone").value;
    let address = document.getElementById("address").value;

    document.getElementById("form-status").textContent =
        "Cảm ơn " + fullname + "! Bạn đã nhập đầy đủ thông tin.";

    alert(
        "Thông tin đặt hàng:\n" +
        "Họ tên: " + fullname + "\n" +
        "Số điện thoại: " + phone + "\n" +
        "Địa chỉ: " + address +
        "\n\nĐây là website demo, chưa gửi đơn hàng đến cửa hàng."
    );
}
</script>

</body>
</html>

