# Machine Translation English to Vietnamese

## System Description
Đây là một hệ thống dịch máy tự động (Machine Translation) dùng để dịch văn bản từ tiếng Anh sang tiếng Việt và ngược lại. Dự án triển khai và so sánh các kiến trúc Học Sâu (Deep Learning) phổ biến bao gồm **Recurrent Neural Networks (RNN) kết hợp Attention Mechanism** và **Transformer**, cung cấp quy trình hoàn chỉnh từ phân tích dữ liệu, huấn luyện mô hình, kiểm thử (inference), cho đến việc đóng gói thành ứng dụng tương tác.

## Key Features
- **Đa dạng kiến trúc:** Huấn luyện và đánh giá trên nhiều cấu trúc khác nhau (RNN + Attention, Transformer).
- **Phân tích dữ liệu trực quan:** Cung cấp file `Data Visualization` để thấu hiểu đặc tính của bộ dữ liệu ngữ liệu song ngữ.
- **Đánh giá & Dự đoán (Inference):** Có luồng inference độc lập hỗ trợ dịch các câu đầu vào từ người dùng.
- **Giao diện tương tác (App):** Đi kèm với một ứng dụng web/giao diện người dùng đơn giản (trong file `app.ipynb`) để thao tác dịch trực tiếp.

## Tech Stack
- **Ngôn ngữ lập trình:** Python
- **Môi trường phát triển:** Jupyter Notebook
- **AI / Deep Learning Framework:** TensorFlow 
- **Data Processing & Visualization:** Pandas, NumPy, Matplotlib
- **Ứng dụng Demo:** Streamlit