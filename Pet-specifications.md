## Nhận nuôi pet
Mỗi pet tương ứng với một ví tiết kiệm, một người có thể nhận nuôi nhiều pet
Hai màn hình chính là màn hình 
* **Home** : Danh sách các pet đã nhận nuôi và button nhận nuôi pet
* **Detail** : Màn hính chi tiết Pet gồm button để gửi tiền (cho ăn) và rút (thịt)

## Màu sắc (hoặc hình dạng), kích cỡ
### Màu sắc (hoặc hình dạng)
Dựa vào tỉ lệ sồ ngày tiết kiệm so với số ngày mục tiêu
* 0%
* 30%
* 50%
* 70%
* 100%

### Kích cỡ quy định theo tỉ lệ lượng tiền tiết kiệm được  
* 0% 
* 30%
* 50%
* 70%
* 100%

## Tổ chức lưu trữ dữ liệu chơi

### SpriteSheet của từng Pet:
Mỗi Pet là một folder:
  * Chứa các folder của từng pet. VD:

    pets/
>        ---->/yeti
>           ---->/yeti_yellow
>           ---->/yeti_red
>        ---->/wolf
>           ---->/tiny
>           ---->/medium

### Tổ chức file json dữ liệu createjs:
Mỗi loại pet sẽ có một file json tương ứng:

> Một mảng json các phần tử là từng loại pet theo màu sắc hoặc hình dạng (yeti hồng, trắng, vàng) 

> Trong mỗi phần tử lưu các animation tưởng ứng (đi, chạy, ngồi) 


```json
[{
    "walk" :{
     "framerate": 20,
     "frames": [
      [0, 0, 174, 64, 0, 0, 0],
      [174, 0, 172, 63, 0, 0, 0],
      [346, 0, 170, 63, 0, 0, 0],
      [516, 0, 170, 63, 0, 0, 0]
     ],

    "animations": {
      "116": { "frames": [0] },
      "117": { "frames": [1] },
      "118": { "frames": [2] },
      "119": { "frames": [3] }
    }
   }
  },
  {
    "run" :{
      "framerate": 20,
      "frames": [
       [0, 0, 174, 64, 0, 0, 0],
       [174, 0, 172, 63, 0, 0, 0],
       [346, 0, 170, 63, 0, 0, 0],
       [516, 0, 170, 63, 0, 0, 0]
      ],

      "animations": {
        "116": { "frames": [0] },
        "117": { "frames": [1] },
        "118": { "frames": [2] },
        "119": { "frames": [3] }
     }
   }
  },
  {
    "walk" :{
     "framerate": 20,
     "frames": [
      [0, 0, 174, 64, 0, 0, 0],
      [174, 0, 172, 63, 0, 0, 0],
      [346, 0, 170, 63, 0, 0, 0],
      [516, 0, 170, 63, 0, 0, 0]
     ],

    "animations": {
      "116": { "frames": [0] },
      "117": { "frames": [1] },
      "118": { "frames": [2] },
      "119": { "frames": [3] }
    }
   }
  },
  {
    "run" :{
      "framerate": 20,
      "frames": [
       [0, 0, 174, 64, 0, 0, 0],
       [174, 0, 172, 63, 0, 0, 0],
       [346, 0, 170, 63, 0, 0, 0],
       [516, 0, 170, 63, 0, 0, 0]
      ],

      "animations": {
        "116": { "frames": [0] },
        "117": { "frames": [1] },
        "118": { "frames": [2] },
        "119": { "frames": [3] }
     }
   }
  }
 ]
```