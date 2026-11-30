# Bài tập CTDL&GT – 211131
- Họ tên: Hoàng Quốc Thái Đoàn
- MSV: 10125076
- Lớp: 10125N.1

| Buổi | Nội dung | Thư mục | Trạng thái |
|---|---|---|---|
| 01 | Đệ quy | Buoi01_DeQuy | Đã nộp |
| 02 | Danh sách | Buoi02_DanhSach | Đã nộp |
| 03 | Stack và Queue | Buoi03_Stack_Queue | Đã nộp  |
| 04 | Cây | Buoi04_Cay | Đã nộp  |
| 05 | Sắp xếp | Buoi05_SapXep | Chưa nộp |
| 06 | Tìm kiếm | Buoi06_TimKiem | Chưa nộp |
| BTL | Bài tập lớn | BaiTapLon | Chưa nộp |

1. Xác định Input / Output
- **Input:** Một mảng số nguyên `nums` có độ dài $n$ ($1 \le n \le 50000$), giá trị từng phần tử nằm trong đoạn $[-50000, 50000]$ và có thể có các số trùng nhau.
- **Output:** Chính mảng `nums` ban đầu nhưng các phần tử đã được sắp xếp theo thứ tự tăng dần.
- **Yêu cầu ràng buộc:** Không dùng các hàm sort có sẵn của thư viện, tốc độ chạy đạt $O(n \log n)$ và hạn chế tối đa việc cấp phát thêm bộ nhớ phụ.

## 2. Xác định giải thuật
Để đáp ứng yêu cầu độ phức tạp thời gian luôn ổn định ở mức $O(n \log n)$ kể cả trong trường hợp xấu nhất và không tốn bộ nhớ mảng phụ ($O(1)$ space), em chọn giải thuật **Heap Sort (Sắp xếp vun đống)**.

Cách hoạt động của thuật toán chia làm 2 phần chính:
- **Vun đống cực đại (Build Max-Heap):** Xem mảng như một cây nhị phân hoàn chỉnh (với nút cha ở vị trí `i` thì con trái ở `2*i + 1`, con phải ở `2*i + 2`). Ta điều chỉnh lại các phần tử từ dưới lên trên sao cho mọi nút cha đều lớn hơn hoặc bằng hai nút con của nó. Sau bước này, số lớn nhất mảng chắc chắn nằm ở đầu mảng (`nums[0]`).
- **Đưa phần tử lớn nhất về cuối và vun đống lại:** Hoán đổi phần tử đầu mảng (`nums[0]`) với phần tử cuối cùng của phần mảng chưa sắp xếp. Lúc này phần tử lớn nhất đã nằm đúng vị trí ở cuối, ta giảm kích thước vùng đang xét đi 1 và tiếp tục gọi hàm `Heapify` từ gốc để đẩy số lớn nhất tiếp theo lên đầu. Cứ lặp lại như vậy cho đến khi hết mảng.

3. Mã giả (Pseudocode)

```text
Hàm Heapify(mảng A, số lượng phần tử n, vị trí gốc i):
    largest = i
    left = 2 * i + 1
    right = 2 * i + 2

    Nếu left < n và A[left] > A[largest] thì:
        largest = left

    Nếu right < n và A[right] > A[largest] thì:
        largest = right

    Nếu largest != i thì:
        Hoán đổi A[i] và A[largest]
        Gọi đệ quy Heapify(A, n, largest)

Hàm HeapSort(mảng A):
    n = độ dài của A

    Cho i chạy từ (n / 2 - 1) giảm dần về 0:
        Gọi Heapify(A, n, i)

    Cho i chạy từ (n - 1) giảm dần về 1:
        Hoán đổi A[0] và A[i]
        Gọi Heapify(A, i, 0)

    Trả về A
4. Demo chạy từng bước với mảng 5 phần tửCho mảng ban đầu gồm 5 phần tử: nums = [7, 2, 9, 4, 5] ($n = 5$).
    Bước 1: Tạo Max-Heap (duyệt $i$ từ $5/2 - 1 = 1$ về $0$)Với $i = 1$ (nums[1] = 2): Hai con là nums[3] = 4 và nums[4] = 5. Số lớn nhất là 5, ta đổi chỗ 2 và 5 $\rightarrow$ mảng thành [7, 5, 9, 4, 2].Với $i = 0$ (nums[0] = 7): Hai con là nums[1] = 5 và nums[2] = 9. Số lớn nhất là 9, ta đổi chỗ 7 và 9 $\rightarrow$ mảng thành [9, 5, 7, 4, 2].(Xong bước này ta có Max-Heap hoàn chỉnh với phần tử lớn nhất là 9 nằm ở đầu).
    Bước 2: Hoán đổi đầu - cuối và vun đống lạiLần 1 ($i = 4$): Đổi 9 với 2 $\rightarrow$ [2, 5, 7, 4, | 9]. Vun đống lại 4 số đầu: 7 lớn nhất nên đổi chỗ với 2 $\rightarrow$ [7, 5, 2, 4, | 9].Lần 2 ($i = 3$): Đổi 7 với 4 $\rightarrow$ [4, 5, 2, | 7, 9]. Vun đống lại 3 số đầu: 5 lớn nhất nên đổi chỗ với 4 $\rightarrow$ [5, 4, 2, | 7, 9].Lần 3 ($i = 2$): Đổi 5 với 2 $\rightarrow$ [2, 4, | 5, 7, 9]. Vun đống lại 2 số đầu: 4 lớn nhất nên đổi chỗ với 2 $\rightarrow$ [4, 2, | 5, 7, 9].Lần 4 ($i = 1$): Đổi 4 với 2 $\rightarrow$ [2, | 4, 5, 7, 9].Kết quả thu được: [2, 4, 5, 7, 9].
    5. Mã nguồn chương trình 
    using System;

public class Solution 
{
    public int[] SortArray(int[] nums) 
    {
        int n = nums.Length;

        for (int i = n / 2 - 1; i >= 0; i--) 
        {
            Heapify(nums, n, i);
        }

        for (int i = n - 1; i > 0; i--) 
        {
            int temp = nums[0];
            nums[0] = nums[i];
            nums[i] = temp;

            Heapify(nums, i, 0);
        }

        return nums;
    }

    private void Heapify(int[] nums, int n, int i) 
    {
        int largest = i;
        int left = 2 * i + 1;
        int right = 2 * i + 2;

        if (left < n && nums[left] > nums[largest]) 
            largest = left;

        if (right < n && nums[right] > nums[largest]) 
            largest = right;

        if (largest != i) 
        {
            int swap = nums[i];
            nums[i] = nums[largest];
            nums[largest] = swap;

            Heapify(nums, n, largest);
        }
    }
}

class Program 
{
    static void Main() 
    {
        Solution sol = new Solution();
        int[] arr = { 7, 2, 9, 4, 5 };

        Console.WriteLine("Mang ban dau: " + string.Join(", ", arr));
        int[] result = sol.SortArray(arr);
        Console.WriteLine("Mang sau khi sap xep: " + string.Join(", ", result));
    }
}
