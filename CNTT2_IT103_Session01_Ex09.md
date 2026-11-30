---


---

<h3 id="phân-tích-4-tình-huống">1. Phân tích 4 tình huống</h3>
<ul>
<li><strong>A :</strong>  <strong>Được gửi</strong> — Đủ điều kiện vì 4–5 sao không cần lý do và nhận xét là tùy chọn.</li>
<li><strong>B:</strong>  <strong>Không được gửi</strong> — Chấm 1–3 sao bắt buộc chọn ít nhất 1 lý do</li>
<li><strong>C :</strong>  <strong>Không được gửi</strong> — Nhận xét vượt giới hạn 200 ký tự 15 ký tự</li>
<li><strong>D :</strong>  <strong>Không được gửi</strong> — Đã quá hạn đánh giá 48 giờ kể từ khi giao thành công.</li>
</ul>
<h3 id="user-flow-ngắn">2. User Flow ngắn</h3>
<p>flowchart TD<br>
A[“1. Mở đánh giá”] --&gt; B{“2. Quá 48 giờ?”}<br>
B --&gt;|“Có”| C[“3. Báo hết hạn -&gt; Trang chủ”]<br>
B --&gt;|“Không”| D[“4. Chọn sao/lý do/nhận xét/Bỏ qua”]<br>
D --&gt;|“Bỏ qua”| H[“8. Về Trang chủ”] D --&gt;|“Gửi”| E{“5. 1-3 sao &amp; thiếu lý do?”}<br>
E --&gt;|“Có”| F[“6. Báo lỗi &amp; kiểm tra &lt;=200 ký tự”]<br>
F --&gt; D<br>
E --&gt;|“Không”| G[“7. Gửi xong -&gt; Trang chủ”]</p>
<h3 id="wireframe-màn-hình-đánh-giá">3.Wireframe màn hình Đánh giá</h3>
<p>±-------------------------------------------+<br>
| [Bỏ qua] -&gt; Trang chủ                              |<br>
|                                                                    |<br>
| ĐÁNH GIÁ QUÁN ĂN                            |<br>
| Sao (bắt buộc): ☆ ☆ ☆ ☆ ☆                    |<br>
|                                                                    |<br>
| [Hiện khi 1-3 sao]                                     |<br>
| Nhắc (53/60): Vui lòng chọn ít nhất 1 lý   |<br>
| do vì bạn chấm dưới 4 sao.                 |<br>
| [Món nguội] [Giao chậm] [Thiếu món]        |<br>
| [Đóng gói chưa tốt] [Lý do khác]             |<br>
|                                                                     |<br>
| Nhận xét (tùy chọn):                                |<br>
| ±---------------------------------------+ |<br>
| | Nhập nội dung…                       | |<br>
| ±---------------------------------------+ |<br>
|                               0/200 ký tự |<br>
|                                                                 |<br>
| [        Gửi đánh giá (&gt;=48 dp)         ] |<br>
±-------------------------------------------+</p>

