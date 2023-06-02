
***



Một phần mềm khi trong quá trình phát triển thường dành phần lớn thời gian từ 40-80% để duy trì và bảo trì phần mềm, vì vậy công việc của một developer không chỉ là viết code để xây dựng ứng dụng đó, mà còn phải tuân thủ theo các quy định code (coding convention) để giúp những dòng code mình tạo ra giúp người sau dễ đọc, dễ bảo trì và có thể tái sử dụng, vì lẽ đó sau đây là một số các coding convention mà Bili Devs nên tuân thủ:<br />

## File structures <br />
```
└── /Tên module
  ├── /index.tsx - file container chứa toàn bộ logic và tập trung các components
  ├── /components - folder with reusable components như Header, Footer, Content
  ├── /services.ts - chứa các hàm call api (query function - gọi theo react query)
  ├── /slice.ts - redux reducer
  ├── /utils - utilities, helpers, constants.
  ├── interface.ts define type for constants, data
  └── hooks - folder with custom hooks use for components
  └──common ( nếu có các component tái sử dụng được trong cả module đó thì di chuyển vào đây )
  ```
# Example about file structures
<img width="372" alt="Ảnh chụp Màn hình 2023-06-02 lúc 13 55 22" src="https://github.com/bilisoftware/knows-how/assets/95064792/fc3f9b59-f242-4c8a-8742-cd70d9f63a42">

## Divide UI into components
- Khi làm một màn hình, luôn phải tách nhỏ các bộ phận của màn hình đó ra như là: Header, Content, Footer. Việc này sẽ giúp code clean và dễ tái sử dụng lại
- Và tất cả các component vừa được tách sẽ tập trung lại file index.tsx (container) để handle toàn bộ logic
- Trong các component sẽ cố gắng dispatch toàn bộ data của component đó lên container để xử lí logic và trigger api,...
<img width="988" alt="Ảnh chụp Màn hình 2023-06-02 lúc 14 03 35" src="https://github.com/bilisoftware/knows-how/assets/95064792/1b003993-1bc8-48fd-8a3a-88857b20b19e">
<img width="605" alt="Ảnh chụp Màn hình 2023-06-02 lúc 14 07 52" src="https://github.com/bilisoftware/knows-how/assets/95064792/56d3ae01-e483-462f-8273-121167bb10ff">

## Constants
- Khi tạo biến sẽ chỉ sử dụng let hoặc constant, ko sử dụng var
- Không được dùng các giá trị đơn lẻ để so sánh, truyền lên gọi api,… mà phải đặt thành constant để nhỡ sau này có thay đổi thì chỉ việc thay đổi 1 chỗ, tránh bị bỏ sót gây ra bug
<img width="482" alt="Ảnh chụp Màn hình 2023-06-02 lúc 14 15 04" src="https://github.com/bilisoftware/knows-how/assets/95064792/2d079aa5-80b1-4654-b317-6d29a39ca931">

- Các điều kiện khi có 2 điều kiện đồng thời trở lên phải được đặt thành constant
<img width="631" alt="Ảnh chụp Màn hình 2023-06-02 lúc 14 17 19" src="https://github.com/bilisoftware/knows-how/assets/95064792/15009210-3f15-40cc-b13e-4389867b174c">


  ## Naming convention:
- File name luôn được đặt theo kiểu PascalCase ví dụ: RegisterForm
- Tên biến thì tuân thủ theo camelCase: formValue, onChange,…
- Nếu tên biến type boolean thì prefix sẽ là has, is ví dụ: isTrue, hasRegistered,...
- Đặt tên hàm phải bắt đầu bằng động từ: handlePress, doSomething,…

## Lodash
- Trong dự án, Bili Devs sẽ thống nhất sử dụng:
```import _ from 'lodash'```
Điều này tránh việc 2 người thay đổi chung 1 file, người trước ```import _ ```, còn người sau lại ```import lodash``` làm file đó bị conflict dẫn đến code của người sau ko chạy như mong muốn với những gì người trước đã làm

## Props
- Khi nhận props vào một component sử dụng destructuring để lấy giá trị, nhận props theo cách này sẽ sử dụng trực tiếp được props đó ngay giúp giảm số lượng code
<img width="393" alt="Ảnh chụp Màn hình 2023-06-02 lúc 14 50 35" src="https://github.com/bilisoftware/knows-how/assets/95064792/7570907a-49e7-4dd9-a573-79c90bdecf10">

### Note:
- Luôn sử dụng optional chaining ‘?.’ để giảm thiểu undefined data gây ra crash app
- Sử dụng arrow function để code cleaner
- Đặt comment code giải thích ‘Tại Sao’ lại handle như vậy ở những chỗ dễ gây confuse cho người sau
- Bỏ console.log trước khi commit code (cái này trong dự án có thể cài tool để nhắc)
- Commit message phải có nghĩa, rõ ràng code trong commit đó là làm gì, ví dụ implement login ui, mapping api for login screen, fix bug ticket ‘id ticket’,… không được đặt chung chung như fix bug,…
- Validate form phải sử dụng React Hook Form không validate manual 
- Coding UI sử dụng Native Base, Chakra Ui, Material Ui
- Không tự ý thêm thư viện ngoài những cái có sẵn mà chưa có sự xác nhận của leader