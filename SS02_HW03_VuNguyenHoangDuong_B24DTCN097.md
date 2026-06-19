1. Phân tích nguyên lý sinh lỗi ảo giác (Hallucination)

Hallucination là hiện tượng AI tạo ra thông tin có vẻ hợp lý nhưng thực tế không chính xác hoặc không tồn tại. Trong bài toán này, người dùng yêu cầu AI sử dụng phương thức StringUtils.hasSpecialCharacters() của Apache Commons Lang.

Tuy nhiên, thư viện Apache Commons Lang không hề cung cấp phương thức này. Khi gặp yêu cầu như vậy, AI có thể:

Dựa trên xác suất ngôn ngữ để suy đoán rằng một thư viện phổ biến như StringUtils có thể chứa phương thức đó.
Tin rằng thông tin người dùng đưa ra là đúng và cố gắng hoàn thành yêu cầu thay vì kiểm chứng tính tồn tại của API.
Tạo ra mã nguồn sử dụng phương thức không có thật để đáp ứng prompt.

Kết quả là AI sinh ra đoạn code như:

StringUtils.hasSpecialCharacters(text);

Mặc dù cú pháp Java đúng, chương trình sẽ không thể biên dịch vì phương thức này không tồn tại trong thư viện Apache Commons Lang.

Nguyên nhân gốc rễ là prompt đã chứa giả định sai ("mớm mồi") và AI không được yêu cầu xác minh API trước khi sử dụng. Đây là một dạng hallucination thường gặp khi lập trình với AI.

2. Prompt tối ưu mới
Hãy viết một chương trình Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Yêu cầu:

1. Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến đã được công bố chính thức.
2. Trước khi viết mã, hãy xác nhận phương thức hoặc lớp được sử dụng thực sự tồn tại.
3. Giải thích ngắn gọn cơ sở hoạt động của giải pháp.
4. Nếu sử dụng thư viện ngoài, hãy nêu rõ tên thư viện và dẫn nguồn tài liệu chính thức.
5. Không được tự tạo hoặc giả định sự tồn tại của bất kỳ phương thức nào chưa được kiểm chứng.
6. Cung cấp mã nguồn Java hoàn chỉnh trong khối code markdown.
7. Nêu rõ tài liệu tham khảo chính thống chứng minh API được sử dụng tồn tại.
3. Mã nguồn Java sinh ra từ prompt mới

Giải pháp dưới đây sử dụng lớp Pattern và Matcher thuộc package java.util.regex của Java Standard Library. Đây là API chính thức được Oracle cung cấp để xử lý biểu thức chính quy.

import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    public static boolean hasSpecialCharacters(String text) {
        if (text == null || text.isEmpty()) {
            return false;
        }

        // Ký tự không phải chữ cái, số hoặc khoảng trắng
        String regex = "[^a-zA-Z0-9\\s]";

        return Pattern.compile(regex)
                .matcher(text)
                .find();
    }

    public static void main(String[] args) {
        String str1 = "HelloWorld123";
        String str2 = "Hello@World";

        System.out.println(str1 + " -> " + hasSpecialCharacters(str1));
        System.out.println(str2 + " -> " + hasSpecialCharacters(str2));
    }
}