# Wordpress Plugin гэж юу вэ?

`Wordpress Plugin` бол өөрийн `Wordpress website`-д шинэ `feature` болон үйлдэл нэмэх боломж олгох апп юм. Энэ яг л гар утасны апп-тай адил юм. `Plugins` нь таны `website`-д маш жижиг зүйлээс маш том хүртэлх ямар ч өөрчлөлтийг хийж чадна. [Wordpress Plugins](https://wordpress.org/plugins/) сайтд 48000-аас илүү үнэгүй `plugins` байдаг ба `third-party` сайтуудад (Github болон бусад) хэдэн мянган `plugins` байгаа.

# Wordpress Plugin хаанаас хайх вэ?

Та `Wordpress plugins`-ыг үнэтэй эсвэл үнэгүй эсэхээс хамаараад хэд хэдэн ялгаатай газраас хайж болно. Үнэгүй `plugin`-ыг ямар нэг төлбөргүйгээр суулгаж ашиглаж болно. Харин үнэтэй `plugin` нь ихэвчлэн илүү сайн `feature`-үүдтэй байдаг.

Дараах газруудаас та сайн `plugin`-уудыг олох боломжтой
 - [Wordpress.org](https://wordpress.org/) - сайн үнэгүй `plugin`-ууд олох боломжтой `official wordpress plugin` сайт юм.
 - [Code Canyon](https://codecanyon.net/) - зөвхөн үнэтэй `plugin`-уудын олох боломжтой сайт юм.
 - `third-party developers` - ихэнх хөгжүүлэгчид өөрсдийн сайтаар дамжуулан `plugin`-уудыг зардаг. 

# Wordpress Plugin суулгахаас өмнө юуг анхаарах хэрэгтэй вэ?

`Wordpress Plugin` суулгасанаар таны `Wordpress` сайтад `third-party` код нэмэгддэг учраас ямар нэг `plugin` суулгахдаа болгоомжтой байх хэрэгтэй. 

Буруу `plugin` суулгасанаар дараах зүйлүүд учирч болзошгүй. Үүнд:
- Таны сайтд алдаа үүсэх
- Таны сайтын аюулгүй байдлыг алдагдуулах
- Таны сайтыг удаашруулах
- Хортой код нэмэгдэх

Дээрхи асуудлуудаас зайлсхийхийн тулд дараах зүйлүүдийг анхаарах хэрэгтэй. Үүнд:
- Сайн хөгжүүлэгчид эсвэл газрууд (`Wordpress.org` эсвэл `Code Cayon`)-аас суулгахыг хичээх
- `Reviews`-г унших
- `Plugin`-ны хамгийн сүүлд шинэчлэгдсэн хугацаа болон `maintenance` байгаа эсэхийг шалгах

![](https://kinsta.com/wp-content/uploads/2017/09/what-is-a-wordpress-plugin-2.png)

# Wordpress Plugin хэрхэн суулгах вэ?

## 1. Wordpress Admin Dashboard ашиглан Wordpress Plugin хэрхэн суулгах вэ?

Өөрийн `dashboard`-наас `Wordpress Plugin` суулгах нь хамгийн хялбар арга юм. Гэхдээ `Dashboard`-аас суулгах хоёр арга бий. Эхний арга бол `Plugins` цэсний `Add New` товчийг дарж `Plugins` хуудас руу орно. Суулгах хэрэгтэй байгаа `plugin`-аа сонгоод `Install Now` товчийг дарна.

![](https://kinsta.com/wp-content/uploads/2016/09/add-plugin-wordpress-dashboard-1.jpg)

Суулгасаны дараа `Active` товчийг дарна.

![](https://kinsta.com/wp-content/uploads/2016/09/activate-wordpress-plugin-1-1.png)

Одоо та суулгасан `plugin`-аа ашиглах боломжтой.

Харин хоёр дахь арга бол `Plugins` цэсний `Add New` товчийг дарж `Plugins` хуудас руу орно. Хуудасны дээр байрлах `Plugins title`-ын хажууд байрлах `Upload Plugin` товчийг дарна.  

![](https://www.wpbeginner.com/wp-content/uploads/2020/02/uploadpluginbutton.png)

[Wordpress.org](https://wordpress.org/) сайтаас суулгах `plugin`-аа хайж олно. Тэгээд татаж авна.

![](https://kinsta.com/wp-content/uploads/2016/09/wordpress-repository-search-plugin-1.png)

![](https://kinsta.com/wp-content/uploads/2016/09/download-yoast-plugin-1.jpg)

`Upload Plugin` дарсаны дараах `Choose File`-ыг дарж татаж авсан `zip` файлаа сонгоно. Тэгээд `Install Now` товчийг дарна. Үүний дараа `Active Plugin` товч гарч ирэх ба энэ товчийг дарсанаар `plugin` ашиглахад бэлэн болно.

## 2. SFTP ашиглан Wordpress Plugin хэрхэн суулгах вэ?
Хоёр дахь арга бол `Secure File Transfer Protocol` ашиглан `Wordpress Plugin`-ыг гараар суулгах юм. [Wordpress.org](https://wordpress.org/) сайтаас суулгах `plugin`-аа хайж олно. Тэгээд татаж авна.

![](https://kinsta.com/wp-content/uploads/2016/09/wordpress-repository-search-plugin-1.png)

![](https://kinsta.com/wp-content/uploads/2016/09/download-yoast-plugin-1.jpg)

Татаж авсан `zip` файлаа задлаад `FTP client` ашиглан `/public/wp-content/plugins` хавтас руу хуулна.

![](https://kinsta.com/wp-content/uploads/2016/09/install-wordpress-plugin-sftp-1.png) 

Одоо та `Dashboard`-оосоо `Plugins` > `Installed Plugins` цэснээс харж болно.

![](https://kinsta.com/wp-content/uploads/2016/09/activate-plugin-sftp-1.jpg)

`Active` хийсэнээр та `plugin`-аа ашиглах боломжтой болно.

## 3. WP-CLI ашиглан Wordpress Plugin хэрхэн суулгах вэ?

`Wordpress`-г `manage` хийхэд зориулсан `command line tool` болох `WP-CLI` ашиглан `Wordpress Plugin`-ыг суулгаж болно. Ингэхдээ [wordpress.org](https://wordpress.org/) сайтаас суулгах `plugin`-аа хайж олно. Тэгээд `URL`-ын сүүлд байрлах хавтасын хуулж авах хэрэгтэй.

![](https://kinsta.com/wp-content/uploads/2016/09/wp-cli-install-plugin-name-1.png)

Одоо дараах командыг ашиглан суулгана.

```
wp plugin install wordpress-seo
```

![](https://kinsta.com/wp-content/uploads/2016/09/wp-plugin-install-wp-cli-1.png)

Одоо `activate` хийх командыг ажиллуулна.

```
wp plugin activate wordpress-seo
```

![](https://kinsta.com/wp-content/uploads/2016/09/activate-plugin-wp-cli-1.png)
