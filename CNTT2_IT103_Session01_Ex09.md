---


---

<h3 id="mục-tiêu"><strong>1. Mục tiêu</strong></h3>
<ul>
<li>Thiết kế màn hình đánh giá (Rating &amp; Feedback) cân bằng giữa nhu cầu thu thập dữ liệu của hệ thống và sự tiện lợi của người dùng.</li>
<li>Ứng dụng Heuristic #3 (Quyền tự do và kiểm soát - nút Bỏ qua), Heuristic #5 (Phòng ngừa lỗi - kiểm soát ký tự và điều kiện gửi), và Heuristic #9 (Thông báo lỗi thân thiện).</li>
<li>Vẽ User Flow và dựng Wireframe Low-Fidelity tuân thủ các quy tắc nghiệp vụ thực tế.</li>
</ul>
<h3 id="bối-cảnh--vấn-đề"><strong>2. Bối cảnh &amp; Vấn đề</strong></h3>
<p>Sau khi nhận bữa ăn thành công, ứng dụng ShopeeFood mời khách hàng đánh giá quán ăn. Nhiều khách hàng từng bức xúc vì bị ép buộc phải gõ nhận xét dài dòng, không có nút bỏ qua khiến họ phải tắt ứng dụng ngang. Nhóm thiết kế cần xây dựng lại trải nghiệm đánh giá nhanh chóng, mượt mà nhưng vẫn thu thập được lý do khi chất lượng món chưa đạt.</p>
<h3 id="quy-tắc-nghiệp-vụ"><strong>3. Quy tắc nghiệp vụ</strong></h3>
<ul>
<li><strong>Quy tắc chấm sao:</strong> Thang điểm từ 1 đến 5 sao (bắt buộc phải chọn số sao để gửi).</li>
<li><strong>Quy tắc chọn lý do:</strong> Nếu chấm từ <strong>1 đến 3 sao</strong>, khách hàng <strong>bắt buộc phải chọn ít nhất 1 lý do</strong> (ví dụ: <em>Món nguội, Giao chậm, Thiếu món, Đóng gói chưa tốt, Lý do khác</em>). Nếu chấm 4 hoặc 5 sao thì không bắt buộc chọn lý do.</li>
<li><strong>Ô nhận xét văn bản:</strong> Là trường tùy chọn (không bắt buộc). Giới hạn tối đa <strong>200 ký tự</strong> và bắt buộc có bộ đếm ký tự hiển thị trực quan (ví dụ: <code>0/200</code>).</li>
<li><strong>Lối thoát khẩn cấp:</strong> Luôn có nút <code>Bỏ qua</code> để khách hàng có thể thoát ra trang chủ bất cứ lúc nào.</li>
<li><strong>Thời hạn đánh giá:</strong> Chỉ được gửi đánh giá trong vòng <strong>48 giờ</strong> kể từ thời điểm giao hàng thành công.</li>
</ul>
<p><strong>4 Tình huống kiểm thử:</strong></p>
<ul>
<li><strong>Tình huống A:</strong> Khách chấm 5 sao, không chọn lý do, không viết nhận xét <span class="katex--inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>→</mo></mrow><annotation encoding="application/x-tex">\rightarrow</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.36687em; vertical-align: 0em;"></span><span class="mrel">→</span></span></span></span></span> Bấm Gửi.</li>
<li><strong>Tình huống B:</strong> Khách chấm 2 sao, chưa chọn lý do nào <span class="katex--inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>→</mo></mrow><annotation encoding="application/x-tex">\rightarrow</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.36687em; vertical-align: 0em;"></span><span class="mrel">→</span></span></span></span></span> Bấm Gửi.</li>
<li><strong>Tình huống C:</strong> Khách chấm 3 sao, <strong>đã chọn xong lý do ‘Món nguội’</strong> (điều kiện chọn lý do đã đủ), nhưng ô nhận xét dài <strong>215 ký tự</strong>, vượt giới hạn 200 <span class="katex--inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>→</mo></mrow><annotation encoding="application/x-tex">\rightarrow</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.36687em; vertical-align: 0em;"></span><span class="mrel">→</span></span></span></span></span> Bấm Gửi.</li>
<li><strong>Tình huống D:</strong> Khách mở lại đơn hàng sau <strong>49 giờ</strong> để gửi đánh giá.</li>
</ul>
<h3 id="yêu-cầu-đầu-ra"><strong>4. Yêu cầu đầu ra</strong></h3>
<p>Sinh viên hoàn thành 3 bước (thời gian làm bài: 30 phút):</p>
<ol>
<li><strong>Bước 1: Phân tích 4 tình huống (bảng ngắn).</strong>
<ul>
<li>Với A, B, C, D: ghi gửi được hay không và vì sao, mỗi tình huống một câu.</li>
<li>Ở tình huống C: nêu nhận xét vượt bao nhiêu ký tự (<span class="katex--inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>215</mn><mo>−</mo><mn>200</mn><mo>=</mo><mn>15</mn></mrow><annotation encoding="application/x-tex">215 - 200 = 15</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.72777em; vertical-align: -0.08333em;"></span><span class="mord">215</span><span class="mspace" style="margin-right: 0.222222em;"></span><span class="mbin">−</span><span class="mspace" style="margin-right: 0.222222em;"></span></span><span class="base"><span class="strut" style="height: 0.64444em; vertical-align: 0em;"></span><span class="mord">200</span><span class="mspace" style="margin-right: 0.277778em;"></span><span class="mrel">=</span><span class="mspace" style="margin-right: 0.277778em;"></span></span><span class="base"><span class="strut" style="height: 0.64444em; vertical-align: 0em;"></span><span class="mord">15</span></span></span></span></span>).</li>
</ul>
</li>
<li><strong>Bước 2: Vẽ User Flow ngắn trên FigJam (tối đa 8 ô).</strong>
<ul>
<li>Hai hình thoi: <code>Đã quá 48 giờ?</code> và <code>Từ 1 đến 3 sao mà chưa chọn lý do?</code>, mỗi hình thoi có 2 lối ra có nhãn.</li>
<li>Luôn có nhánh <code>Bỏ qua</code> dẫn về trang chủ; không nhánh cụt.</li>
</ul>
</li>
<li><strong>Bước 3: Dựng wireframe màn hình Đánh giá (đen - trắng - xám, chữ tiếng Việt).</strong>
<ul>
<li>Gồm: 5 ngôi sao, cụm lý do (hiện khi từ 1 đến 3 sao), ô nhận xét kèm bộ đếm <code>0/200</code>, nút <code>Bỏ qua</code> và nút <code>Gửi đánh giá</code> từ <span class="katex--inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>48</mn><mo>×</mo><mn>48</mn></mrow><annotation encoding="application/x-tex">48 \times 48</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.72777em; vertical-align: -0.08333em;"></span><span class="mord">48</span><span class="mspace" style="margin-right: 0.222222em;"></span><span class="mbin">×</span><span class="mspace" style="margin-right: 0.222222em;"></span></span><span class="base"><span class="strut" style="height: 0.64444em; vertical-align: 0em;"></span><span class="mord">48</span></span></span></span></span> dp.</li>
<li>Viết một câu nhắc chọn lý do (<span class="katex--inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>≤</mo><mn>60</mn></mrow><annotation encoding="application/x-tex">\le 60</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.77194em; vertical-align: -0.13597em;"></span><span class="mrel">≤</span><span class="mspace" style="margin-right: 0.277778em;"></span></span><span class="base"><span class="strut" style="height: 0.64444em; vertical-align: 0em;"></span><span class="mord">60</span></span></span></span></span> ký tự), ghi số ký tự đã đếm.</li>
</ul>
</li>
</ol>

