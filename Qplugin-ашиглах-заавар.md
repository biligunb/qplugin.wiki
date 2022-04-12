## Өмнөх шаардлага
1. [Woocommerce](https://woocommerce.com) `plugin` ашигладаг байна.
2. [Qpay](http://qpay.mn)-ын эрхтэй байна.

## Суулгалт
1. Манай `plugin` [сүүлийн хувилбар](https://github.com/biligunb/qplugin/tree/main/versions)ыг татаж авна.
2. Өөрийн `wordpress` сайтын `Admin` руу орно.
3. `Plugins > Add New` цэс рүү орно.
4. [Qpay gateway]() `plugin`-ыг суулгаад `Active` хийнэ.
5. `Woocommerce > Settings` цэс рүү орно.
6. `Payments` таб руу орно.
7. `QPlugin Gateway`-ын `Manage` товчийг дарна.
8. Тохиргооны талбаруудыг үнэн зөвөөр бөглөөд хадгална.

## Ашиглалт
1. Өөрийн `wordpress` сайт руу орно.
2. Бүтээгдэхүүн сонгоод `cart` руу нэмнэ.
![Screen Shot 2022-04-12 at 17 53 54](https://user-images.githubusercontent.com/25860375/162934157-4bcce6ef-650e-47e5-acac-23504ceb117b.png)
3. `Cart` руу орно.
4. `Proceed to checkout` товчийг дарна.
![Screen Shot 2022-04-12 at 17 54 20](https://user-images.githubusercontent.com/25860375/162934237-d5c2bdf4-24ff-4758-8c03-8a13b2ae4be1.png)
5. `Payment method` сонголтоос `QPay`-ыг сонгоно.
6. `Place order` товчийг дарна.
![Screen Shot 2022-04-12 at 17 54 51](https://user-images.githubusercontent.com/25860375/162934354-35860088-727f-4d15-bb7b-b2907a45c33b.png)
7. `Modal` дээр гарч ирсэн `QPay`-ын `QRcode`-ыг утсаар уншуулж төлбөрөө төлнө. Уг `QRcode` нь `120сек` хугацаанд хүчинтэй байна.
![Screen Shot 2022-04-12 at 17 54 58](https://user-images.githubusercontent.com/25860375/162934477-c2422fbe-a2ca-455a-875e-afc55a99682c.png)
8. Хэрвээ төлбөр төлөлт амжилттай болвол төлбөр төлөлт амжилттай гэсэн `modal` харуулна.
![Screen Shot 2022-04-12 at 17 55 20](https://user-images.githubusercontent.com/25860375/162934523-bbbb0cc8-3be3-4b21-bd6e-508b5875cc7e.png)
9. Хэрвээ төлбөр төлөлт амжилтгүй болвол захиалга амжилтгүй болсон `modal` харуулна.
![Screen Shot 2022-04-12 at 17 56 08](https://user-images.githubusercontent.com/25860375/162934549-acf8c262-fb31-4787-9c3a-80ff73561fe8.png)

