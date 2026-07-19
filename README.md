<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bài Kiểm Tra: Môi trường Bán lẻ điện tử (Chương 2)</title>
    <style>
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            background-color: #f4f7f6; 
            color: #333; 
            line-height: 1.6; 
            padding: 20px; 
            margin: 0;
        }
        .container { 
            max-width: 800px; 
            margin: 0 auto; 
            background: #fff; 
            padding: 30px; 
            border-radius: 8px; 
            box-shadow: 0 4px 12px rgba(0,0,0,0.1); 
        }
        h1 { 
            text-align: center; 
            color: #2c3e50; 
            border-bottom: 2px solid #e67e22;
            padding-bottom: 10px;
            margin-bottom: 30px;
        }
        .question-block { 
            margin-bottom: 25px; 
            padding: 20px; 
            border: 1px solid #e0e0e0; 
            border-radius: 8px;
            background-color: #fafafa;
        }
        .question-text { 
            font-weight: 600; 
            margin-bottom: 15px; 
            font-size: 1.15em; 
            color: #2c3e50;
        }
        .level-badge {
            display: inline-block;
            padding: 3px 8px;
            border-radius: 12px;
            font-size: 0.75em;
            font-weight: bold;
            color: #fff;
            margin-bottom: 10px;
        }
        .lvl-nho { background-color: #3498db; }
        .lvl-hieu { background-color: #2ecc71; }
        .lvl-apdung { background-color: #f39c12; }
        .lvl-tinhhuong { background-color: #e74c3c; }
        .options { 
            list-style-type: none; 
            padding: 0; 
            margin: 0;
        }
        .options li { 
            margin-bottom: 10px; 
        }
        .options label { 
            display: flex; 
            align-items: center;
            padding: 12px 15px; 
            background: #fff; 
            border: 1px solid #ddd; 
            border-radius: 5px; 
            cursor: pointer; 
            transition: all 0.2s; 
        }
        .options label:hover { 
            background: #fdf3e7; 
            border-color: #e67e22;
        }
        .options input { 
            margin-right: 15px; 
            transform: scale(1.2);
        }
        .submit-btn { 
            display: block; 
            width: 100%; 
            padding: 15px; 
            font-size: 1.2em; 
            font-weight: bold;
            color: #fff; 
            background-color: #e67e22; 
            border: none; 
            border-radius: 5px; 
            cursor: pointer; 
            transition: background 0.3s; 
            margin-top: 30px; 
        }
        .submit-btn:hover { 
            background-color: #d35400; 
        }
        .explanation { 
            display: none; 
            margin-top: 15px; 
            padding: 15px; 
            background-color: #fdf3e7; 
            border-left: 5px solid #e67e22; 
            font-size: 0.95em; 
            border-radius: 4px;
        }
        .correct-label { 
            background-color: #d4edda !important; 
            border-color: #c3e6cb !important; 
            color: #155724; 
            font-weight: bold;
        }
        .incorrect-label { 
            background-color: #f8d7da !important; 
            border-color: #f5c6cb !important; 
            color: #721c24; 
        }
        #result-container { 
            display: none; 
            text-align: center; 
            margin-top: 30px; 
            padding: 25px; 
            background-color: #d4edda; 
            border-radius: 8px; 
            border: 2px solid #c3e6cb; 
        }
        #result-text { 
            font-size: 1.8em; 
            font-weight: bold; 
            color: #155724; 
            margin-bottom: 10px;
        }
        #retry-btn {
            padding: 10px 20px;
            font-size: 1em;
            color: #fff;
            background-color: #3498db;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 15px;
        }
        #retry-btn:hover {
            background-color: #2980b9;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Bài Kiểm Tra: Môi trường Bán lẻ điện tử (Chương 2)</h1>
    <div id="quiz-container"></div>
    <button class="submit-btn" id="submit-btn" onclick="submitQuiz()">Xem tổng kết điểm</button>
    
    <div id="result-container">
        <div id="result-text"></div>
        <button id="retry-btn" onclick="location.reload()">Làm lại bài thi (Trộn câu hỏi)</button>
    </div>
</div>

<script>
    const questionsData = [
        // --- CẤP ĐỘ 1: NHỚ (REMEMBERING) ---
        {
            level: 'Nhớ', class: 'lvl-nho',
            q: 'Luật nào sau đây nằm trong nhóm các luật cơ bản điều chỉnh hoạt động bán lẻ điện tử tại Việt Nam?',
            opts: ['Luật Quản lý nợ công.', 'Luật Bảo vệ người tiêu dùng.', 'Luật Cạnh tranh quốc tế.', 'Luật Đầu tư công.'],
            ans: 1,
            expl: 'Theo bài giảng, các luật cơ bản điều chỉnh hoạt động bán lẻ điện tử bao gồm: Luật Dân sự, Luật Thương mại, Luật Giao dịch điện tử, Luật Sở hữu trí tuệ và Luật Bảo vệ người tiêu dùng.'
        },
        {
            level: 'Nhớ', class: 'lvl-nho',
            q: 'Khi kinh doanh các sản phẩm thuộc nhóm đồ ăn thức uống trên môi trường mạng, doanh nghiệp bắt buộc phải có loại giấy tờ đặc thù nào sau đây?',
            opts: ['Giấy tờ công bố thành phần hóa học của Viện Pasteur.', 'Giấy chứng nhận hoạt động kinh doanh đa cấp.', 'Giấy đăng ký cơ sở đủ điều kiện an toàn vệ sinh.', 'Giấy chứng nhận quy mô nhân sự doanh nghiệp.'],
            ans: 2,
            expl: 'Yêu cầu đặc thù đối với sản phẩm đồ ăn thức uống là: Giấy ĐKKD, Giấy đăng ký cơ sở đủ điều kiện an toàn vệ sinh và Giấy chứng minh nguồn gốc xuất xứ.'
        },
        {
            level: 'Nhớ', class: 'lvl-nho',
            q: 'Mức thuế thu nhập (thuế khoán) phổ biến thường áp dụng cho cá nhân kinh doanh online được đề cập trong bài học là bao nhiêu?',
            opts: ['0.5%', '1.5%', '5.0%', '10%'],
            ans: 1,
            expl: 'Bên cạnh Thuế TNDN (thường là 20% với công ty), mức thuế dành cho cá nhân kinh doanh online thường áp dụng ở mức khoán là 1.5%.'
        },
        {
            level: 'Nhớ', class: 'lvl-nho',
            q: 'Hành vi đánh cắp, sử dụng, tiết lộ, chuyển nhượng thông tin cá nhân của khách hàng được xếp vào nhóm vấn đề nào?',
            opts: ['Tội phạm trong bán lẻ điện tử.', 'Rủi ro về logistics.', 'Xung đột kênh phân phối.', 'Lỗi hệ thống vận hành.'],
            ans: 0,
            expl: 'Các vi phạm liên quan đến đánh cắp, sử dụng, tiết lộ bí mật kinh doanh hoặc thông tin cá nhân được xếp vào danh mục Tội phạm trong bán lẻ điện tử.'
        },
        {
            level: 'Nhớ', class: 'lvl-nho',
            q: 'Công cụ nào của nền tảng Shopee hỗ trợ nhà bán hàng trong việc phân tích từ khóa và tìm kiếm xu hướng thị trường?',
            opts: ['Google Keyword Planner.', 'Tiktok Ads Trendings.', 'Báo cáo xu hướng Lazada.', 'Quân sư bán hàng (Shopee Analytics).'],
            ans: 3,
            expl: 'Trên nền tảng Shopee, công cụ "Quân sư bán hàng" (Shopee Analytics / Trending) được sử dụng để khám phá từ khóa và phân tích xu hướng.'
        },

        // --- CẤP ĐỘ 2: HIỂU (UNDERSTANDING) ---
        {
            level: 'Hiểu', class: 'lvl-hieu',
            q: 'Khái niệm "Trải nghiệm khách hàng" (Customer Experience) trong bán lẻ điện tử được hiểu đầy đủ nhất là gì?',
            opts: ['Là quá trình khách hàng thực hiện thanh toán giỏ hàng thành công.', 'Là việc khách hàng phàn nàn và yêu cầu hoàn tiền dịch vụ.', 'Là toàn bộ quá trình tương tác từ lúc biết đến, tìm kiếm, mua và cả sau khi mua.', 'Là trải nghiệm về thiết kế giao diện (UI) của website bán hàng.'],
            ans: 2,
            expl: 'Trải nghiệm khách hàng là quá trình tương tác toàn diện từ khi khách hàng biết đến doanh nghiệp, tìm kiếm, cân nhắc, mua hàng, sau mua hàng và những lần quay lại tiếp theo.'
        },
        {
            level: 'Hiểu', class: 'lvl-hieu',
            q: 'Trong quá trình xây dựng hồ sơ chân dung khách hàng, khái niệm "Khách hàng không mong muốn" mang ý nghĩa gì?',
            opts: ['Những khách hàng mua số lượng quá nhiều khiến doanh nghiệp cháy hàng.', 'Nhóm khách đòi hỏi chi phí hỗ trợ quá cao, quá khó tính hoặc không đủ ngân sách.', 'Những đối thủ cạnh tranh giả danh người mua hàng để phá hoại.', 'Những khách hàng luôn yêu cầu thanh toán trước qua thẻ tín dụng.'],
            ans: 1,
            expl: 'Khách hàng "không" mong muốn là những đối tượng gây tiêu hao nguồn lực (quá khó tính, tốn quá nhiều chi phí để hỗ trợ, không đủ ngân sách, hoặc sai lĩnh vực mục tiêu).'
        },
        {
            level: 'Hiểu', class: 'lvl-hieu',
            q: 'Giai đoạn ZMOT (Khoảnh khắc sự thật số 0) trong biểu đồ hành trình khách hàng mô tả trạng thái nào sau đây?',
            opts: ['Khách hàng phát sinh nhu cầu và bắt đầu tìm kiếm thông tin về các giải pháp.', 'Khách hàng đang phân tích và so sánh giá cả giữa các bên.', 'Khách hàng đang trực tiếp sử dụng sản phẩm vừa nhận được.', 'Khách hàng viết bài đánh giá (review) sản phẩm trên mạng xã hội.'],
            ans: 0,
            expl: 'ZMOT (Zero Moment of Truth) là khoảnh khắc khách hàng nhận ra nhu cầu và chủ động lên internet tìm kiếm thông tin về giải pháp trước khi đưa ra bất kỳ quyết định nào.'
        },
        {
            level: 'Hiểu', class: 'lvl-hieu',
            q: 'Quy tắc 80/20 được áp dụng trong phân tích doanh thu của top ngành hàng thương mại điện tử có nghĩa là gì?',
            opts: ['Phải giảm giá 80% cho 20% lượng khách hàng trung thành nhất.', 'Chỉ 20% mã sản phẩm bán chạy nhất sẽ mang lại 80% tổng doanh thu cho gian hàng.', '80% ngân sách quảng cáo thường chỉ tạo ra 20% lượng khách hàng mới.', '20% khách hàng thường xuyên phàn nàn về 80% số sản phẩm của cửa hàng.'],
            ans: 1,
            expl: 'Phân tích ngành hàng cho thấy sự phân bổ không đồng đều: Lượng bán x Giá thực bán = Doanh thu, và thực tế chỉ 20% sản phẩm cốt lõi (bán chạy) sẽ mang lại 80% doanh thu.'
        },
        {
            level: 'Hiểu', class: 'lvl-hieu',
            q: 'Việc một nhà bán lẻ tự ý đẩy giá niêm yết của sản phẩm lên rất cao, sau đó tạo chương trình giảm giá sâu (Sale 50%) được coi là vi phạm vấn đề gì?',
            opts: ['Vi phạm chính sách bảo vệ môi trường.', 'Gian lận về giá (Vấn đề đạo đức trong bán lẻ điện tử).', 'Tội phạm đánh cắp thông tin thẻ tín dụng.', 'Kinh doanh theo phương thức đa cấp trái phép.'],
            ans: 1,
            expl: 'Hành vi nâng giá ảo rồi giảm giá sâu nhằm đánh lừa cảm giác của người tiêu dùng là một hình thức "Gian lận về giá", vi phạm đạo đức kinh doanh.'
        },

        // --- CẤP ĐỘ 3: ÁP DỤNG (APPLYING) ---
        {
            level: 'Áp dụng', class: 'lvl-apdung',
            q: 'Để thiết kế một trải nghiệm khách hàng (Customer Experience) xuất sắc, bước thực hành đầu tiên và quan trọng nhất nhà bán lẻ cần phải làm là gì?',
            opts: ['Đổ toàn bộ ngân sách vào chạy quảng cáo Facebook Ads.', 'Lập tức giảm giá đồng loạt mọi sản phẩm trên website.', 'Xác định chân dung khách hàng tiềm năng và cảm nhận hiện tại của họ.', 'Đăng tải hàng loạt bài PR trên các trang báo điện tử.'],
            ans: 2,
            expl: 'Bước đầu tiên trong thực hành trải nghiệm khách hàng là "Xác định phạm vi trải nghiệm muốn xây dựng", bao gồm việc phác họa rõ nét Chân dung khách hàng tiềm năng là ai.'
        },
        {
            level: 'Áp dụng', class: 'lvl-apdung',
            q: 'Khách hàng đặt mua một bộ máy tính. Sau khi nhận hàng, họ tự tay lắp ráp, bật máy lên và trải nghiệm độ mượt mà của màn hình. Hành động này nằm ở giai đoạn nào?',
            opts: ['ZMOT (Khoảnh khắc sự thật số 0).', 'FMOT (Khoảnh khắc sự thật đầu tiên).', 'SMOT (Khoảnh khắc sự thật thứ hai).', 'UMOT (Khoảnh khắc sự thật cuối cùng).'],
            ans: 2,
            expl: 'SMOT là Khoảnh khắc sự thật thứ hai, xảy ra khi khách hàng trực tiếp trải nghiệm (dùng thử, sử dụng thực tế) sản phẩm hoặc dịch vụ họ đã mua.'
        },
        {
            level: 'Áp dụng', class: 'lvl-apdung',
            q: 'Để biết mức giá thị trường, sản phẩm chủ lực và các chương trình khuyến mãi hiện tại của đối thủ trên Shopee, nhà bán hàng nên sử dụng phương pháp phân tích nào?',
            opts: ['Quan sát trực tiếp gian hàng, xem số lượng bán và các deal họ đang chạy.', 'Nhắn tin hỏi thẳng nhân viên chăm sóc khách hàng của đối thủ về doanh thu.', 'Lên Google tìm kiếm các bài viết cũ từ 5 năm trước của đối thủ.', 'Chỉ cần đánh giá mức giá dựa vào hình ảnh bìa của sản phẩm.'],
            ans: 0,
            expl: 'Phân tích đối thủ cạnh tranh trực tiếp đòi hỏi phải theo dõi chiến lược của họ: sản phẩm chủ lực, số lượng bán, mức giá sale và định hướng làm marketing hiện tại ngay trên sàn.'
        },
        {
            level: 'Áp dụng', class: 'lvl-apdung',
            q: 'Khi bạn muốn mở rộng kênh bán hàng sang Tiktok Shop, công cụ nào sau đây là giải pháp chính thống giúp bạn nắm bắt xu hướng quảng cáo video hiện tại?',
            opts: ['Shopee Analytics.', 'Báo cáo xu hướng Lazada.', 'Tiktok Business Resource / Ads Trendings.', 'Google Analytics.'],
            ans: 2,
            expl: 'Để nắm bắt xu hướng từ khóa và video trên Tiktok, nhà bán hàng cần sử dụng tài nguyên của chính nền tảng đó là Tiktok Business Resource (Tiktok Ads Trendings).'
        },
        {
            level: 'Áp dụng', class: 'lvl-apdung',
            q: 'Trong quá trình thiết lập gian hàng, doanh nghiệp của bạn quyết định ký hợp đồng với đơn vị vận chuyển Giao Hàng Nhanh. Quyết định này tương ứng với yếu tố nào trong Mô hình kinh doanh Canvas?',
            opts: ['Nguồn doanh thu (Revenue Streams).', 'Kênh phân phối (Channels).', 'Phân khúc khách hàng (Customer Segments).', 'Đối tác chính (Key Partners).'],
            ans: 3,
            expl: 'Các đơn vị vận chuyển, nhà cung cấp hàng hóa, cổng thanh toán... được xếp vào ô Đối tác chính (Key Partners) để giúp mô hình kinh doanh vận hành trơn tru.'
        },

        // --- CẤP ĐỘ 4: TÌNH HUỐNG (ANALYZING/SITUATIONAL) ---
        {
            level: 'Tình huống', class: 'lvl-tinhhuong',
            q: 'Một shop trên sàn TMĐT bị khóa tài khoản vĩnh viễn. Cảnh sát phát hiện shop này đã lấy thông tin đơn hàng, gọi điện mạo danh nhân viên sàn yêu cầu khách chuyển khoản trước vào tài khoản cá nhân. Đây là hành vi vi phạm gì?',
            opts: ['Tội phạm rửa tiền quốc tế thông qua sàn TMĐT.', 'Kinh doanh theo phương thức đa cấp trái phép.', 'Lừa đảo, đánh cắp thông tin cá nhân của khách hàng.', 'Vi phạm bản quyền hình ảnh sản phẩm.'],
            ans: 2,
            expl: 'Việc lấy thông tin cá nhân của khách, sau đó mạo danh để chiếm đoạt tài sản là hành vi "thực hiện các hành vi lừa đảo khách hàng" và sử dụng trái phép thông tin cá nhân.'
        },
        {
            level: 'Tình huống', class: 'lvl-tinhhuong',
            q: 'Phân tích SWOT của một shop thời trang: (S) Mẫu mã thiết kế độc quyền; (W) Giá thành sản xuất cao; (O) Giới trẻ thích sự cá nhân hóa; (T) Hàng Trung Quốc giá rẻ tràn lan. Chiến lược nào giúp phát huy (S)(O) và né tránh (T)?',
            opts: ['Nhập thêm hàng giá rẻ từ Trung Quốc về bán kèm để cạnh tranh mức giá.', 'Định vị thương hiệu cao cấp, bán giá cao cho tệp khách hàng thích sự độc quyền.', 'Giảm chất lượng vải để hạ giá thành sản phẩm xuống mức rẻ nhất.', 'Ngừng kinh doanh online và chuyển sang mở xưởng may gia công.'],
            ans: 1,
            expl: 'Dựa vào ma trận SWOT, chiến lược S-O (tận dụng điểm mạnh và cơ hội) chỉ ra rằng shop nên khai thác thế mạnh "thiết kế độc quyền" phục vụ nhu cầu "cá nhân hóa" để cạnh tranh bằng chất lượng thay vì lao vào cuộc chiến giá rẻ (T).'
        },
        {
            level: 'Tình huống', class: 'lvl-tinhhuong',
            q: 'Khách hàng mua một chiếc kệ sách gỗ. Khi nhận hàng, họ mở ra nhưng không thấy bảng hướng dẫn lắp ráp, dẫn đến lắp sai và bực tức lên sàn đánh giá 1 sao. Gian hàng đã làm đứt gãy điểm chạm ở giai đoạn nào của biểu đồ CX?',
            opts: ['Giai đoạn "Tìm nơi bán, tham khảo giá cả".', 'Giai đoạn "Đã mua sản phẩm và muốn biết cách sử dụng nó".', 'Giai đoạn "Thôi thúc kết nối, kích thích nhu cầu".', 'Giai đoạn "Đánh giá thông tin trước khi mua".'],
            ans: 1,
            expl: 'Sự cố xảy ra ngay sau khi mua, khi khách hàng "muốn biết cách sử dụng". Việc thiếu hướng dẫn làm đứt gãy sự liền mạch, biến UMOT (chia sẻ trải nghiệm) thành tiêu cực (đánh giá 1 sao).'
        },
        {
            level: 'Tình huống', class: 'lvl-tinhhuong',
            q: 'Bạn bán nấm linh chi nhập khẩu cao cấp (giá 3 triệu/hộp). Bạn chạy quảng cáo nhắm vào tệp "Học sinh cấp 3, sinh viên thích xem phim". Lượt click rất cao nhưng không có đơn hàng. Sai lầm cốt lõi trong xây dựng chân dung khách hàng là gì?',
            opts: ['Sai lầm trong việc phân tích "Mục tiêu & Thách thức" của độ tuổi này.', 'Thiếu thông tin về việc khách hàng sử dụng mạng xã hội nào.', 'Xác định sai nhóm "Thu nhập" và "Độ tuổi" không tương xứng với phân khúc sản phẩm.', 'Bỏ sót yếu tố về tình trạng hôn nhân của khách hàng.'],
            ans: 2,
            expl: 'Sản phẩm cao cấp có giá 3 triệu không phù hợp với tệp học sinh/sinh viên (nhóm có đặc điểm thu nhập thấp, phụ thuộc tài chính). Ngân sách của họ là "điểm hạn chế" lớn nhất.'
        },
        {
            level: 'Tình huống', class: 'lvl-tinhhuong',
            q: 'Doanh nghiệp A bỏ tiền mua lại danh sách 50.000 số điện thoại và lịch sử mua sắm bị rò rỉ từ website của đối thủ cạnh tranh B để gửi tin nhắn chào hàng. Xét về đạo đức và pháp luật bán lẻ điện tử, hành vi này là gì?',
            opts: ['Là hành vi kinh doanh thông minh, chớp thời cơ thị trường.', 'Là hành vi cạnh tranh không lành mạnh và vi phạm bảo mật thông tin người tiêu dùng.', 'Đây chỉ là vi phạm về quyền sở hữu trí tuệ của đối thủ.', 'Được pháp luật bảo vệ nếu doanh nghiệp A không lừa tiền khách hàng.'],
            ans: 1,
            expl: 'Việc mua bán, sử dụng trái phép thông tin cá nhân (đặc biệt là thông tin bị rò rỉ) là hành vi cạnh tranh không lành mạnh, xâm phạm nghiêm trọng quyền riêng tư của khách hàng và vi phạm luật bảo vệ dữ liệu.'
        }
    ];

    function shuffleArray(array) {
        let currentIndex = array.length, randomIndex;
        while (currentIndex !== 0) {
            randomIndex = Math.floor(Math.random() * currentIndex);
            currentIndex--;
            [array[currentIndex], array[randomIndex]] = [array[randomIndex], array[currentIndex]];
        }
        return array;
    }

    let currentQuestions = [];
    let totalScore = 0;
    let answeredQuestions = 0;

    function renderQuiz() {
        // Sao chép và xáo trộn câu hỏi
        currentQuestions = shuffleArray([...questionsData]);
        
        const container = document.getElementById('quiz-container');
        container.innerHTML = '';
        totalScore = 0;
        answeredQuestions = 0;

        currentQuestions.forEach((item, index) => {
            const qBlock = document.createElement('div');
            qBlock.className = 'question-block';
            qBlock.id = `qblock-${index}`;

            // Nhãn cấp độ
            const badge = document.createElement('span');
            badge.className = `level-badge ${item.class}`;
            badge.textContent = `Cấp độ: ${item.level}`;
            qBlock.appendChild(badge);

            const qText = document.createElement('div');
            qText.className = 'question-text';
            qText.textContent = `Câu ${index + 1}: ${item.q}`;
            qBlock.appendChild(qText);

            let optsObj = item.opts.map((opt, i) => ({ text: opt, isCorrect: i === item.ans }));
            optsObj = shuffleArray(optsObj);

            const optionsList = document.createElement('ul');
            optionsList.className = 'options';

            optsObj.forEach((optObj, optIndex) => {
                const li = document.createElement('li');
                const label = document.createElement('label');
                label.id = `label-${index}-${optIndex}`;
                
                const radio = document.createElement('input');
                radio.type = 'radio';
                radio.name = `question-${index}`;
                radio.value = optObj.isCorrect ? 'correct' : 'incorrect';

                radio.addEventListener('change', function() {
                    const allRadios = document.querySelectorAll(`input[name="question-${index}"]`);
                    
                    allRadios.forEach(r => {
                        r.disabled = true;
                        if(r.value === 'correct') {
                            r.closest('label').classList.add('correct-label');
                        }
                    });

                    if (this.value === 'correct') {
                        totalScore++;
                    } else {
                        this.closest('label').classList.add('incorrect-label');
                    }

                    document.getElementById(`expl-${index}`).style.display = 'block';
                    answeredQuestions++;
                });

                label.appendChild(radio);
                label.appendChild(document.createTextNode(optObj.text));
                li.appendChild(label);
                optionsList.appendChild(li);
            });

            qBlock.appendChild(optionsList);

            const explDiv = document.createElement('div');
            explDiv.className = 'explanation';
            explDiv.id = `expl-${index}`;
            explDiv.innerHTML = `<strong>Giải thích:</strong> ${item.expl}`;
            qBlock.appendChild(explDiv);

            container.appendChild(qBlock);
        });
    }

    function submitQuiz() {
        if (answeredQuestions < currentQuestions.length) {
            alert(`Bạn mới làm ${answeredQuestions}/${currentQuestions.length} câu. Hãy hoàn thành hết để xem tổng kết nhé!`);
            return;
        }

        document.getElementById('submit-btn').style.display = 'none';
        const resultContainer = document.getElementById('result-container');
        resultContainer.style.display = 'block';
        document.getElementById('result-text').textContent = `Bạn đã đúng ${totalScore} / ${currentQuestions.length} câu!`;
        
        resultContainer.scrollIntoView({ behavior: 'smooth' });
    }

    window.onload = renderQuiz;
</script>
</body>
</html>
