# Khai phá dữ liệu với Python

Bài thực hành tại Trường Đại học Sài Gòn. [Notebook Pima](Lab02/pima_diabetes_classification.ipynb) minh họa cách khảo sát tám biến đầu vào, so sánh hai cách chuẩn hóa và chuẩn bị dữ liệu cho bài toán phân loại.

## Đọc bài thực hành

- [Lab01](Lab01/lesson1/) gồm bài tập Python, NumPy và Matplotlib.
- [Lab02](Lab02/) gồm notebook và slide. Notebook kiểm tra dữ liệu thiếu, trùng lặp, vẽ histogram, boxplot và ma trận tương quan, rồi chia dữ liệu gốc theo tỷ lệ 70/30.
- Notebook lưu các tập train/test trong `exps/diabetes/data.npz`, bảng dữ liệu trong Excel và bộ mã hóa nhãn dưới dạng Joblib. Phạm vi bài này kết thúc ở bước chuẩn bị dữ liệu.

## Mở notebook

Cài Jupyter, pandas, NumPy, Matplotlib, seaborn, scikit-learn, joblib và openpyxl. Đặt tệp Pima dạng CSV **không có tiêu đề**, gồm tám biến đầu vào và cột nhãn cuối cùng, tại `Lab02/pima-indians-diabetes.csv`. Tệp dữ liệu cần được cung cấp riêng. Mở notebook với thư mục làm việc là `Lab02`.
