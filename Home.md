# **QPlugin**-ий викид тавтай морил!
1. ### PHP гэж юу вэ? [дэлгэрэнгүй](https://github.com/biligunb/qplugin/wiki/1-About-PHP)
   - _Script_ маягийн хэл ба ялангуяа _HTML_ кодчилолд суурилж вэб хөгжүүлэлтэнд хэрэглэгддэг хэл юм.
   - _PHP -> Personal Home Page_ гэсэн үгийн товчлол байсан бөгөөд РНР 3-с хойш **PHP: Hypertext Preprocessor**  болсон
   - Нээлттэй эхийн (Open Source) бөгөөд ихэвчлэн вэб сервер дээр суурилагдан ажилладаг бөгөөд сервер дээр хөрвүүлэгдсэний дараа РНР кодоос HTML хуудас бүтээгдэн бидэнд харагддаг
1. ### WordPress гэж юу вэ? [дэлгэрэнгүй](https://github.com/biligunb/qplugin/wiki/2-About-Wordpress)
   - _WordPress_ нь дэлхийн олон хүмүүсийн ашигладаг _CMS_ (контент удирдлагын систем) бөгөөд вэбийн талаар **тусгай мэдлэггүй хүмүүс ашиглах боломжтой** гэдгээрээ онцлог юм.
     - _WordPress_ нь _PHP_ хэл дээр бичигдсэн.
   - Нийт вэбсайтуудын **35%** ([455 сая](https://digital.com/best-web-hosting/wordpress/statistics)) нь _WordPress_ ашигладаг.
1. ### WordPress plugin гэж юу вэ? [дэлгэрэнгүй](https://github.com/biligunb/qplugin/wiki/3-Wordpress-Plugin)
   - _WordPress Plugin_ бол өөрийн _WordPress_ вэбсайт-д шинэ _feature_ болон үйлдэл нэмэх боломж олгох апп юм.
     - _Plugin_ нь таны вэбсайт-д маш жижиг зүйлээс авахуулаад маш том хүртэлх **ямар ч өөрчлөлтийг** хийж чадна.
   - [Wordpress Plugins](https://wordpress.org/plugins/) сайтд 48000 гаруй үнэгүй _plugins_ байдаг ба _third-party_ сайтуудад (_GitHub_ болон бусад) хэдэн мянган _plugins_ байгаа
1. ### WooCommerce гэж юу вэ? [дэлгэрэнгүй](https://github.com/biligunb/qplugin/wiki/4-Woocommerce)
   - _WooCommerce_ бол _Wordpress_-н нээлттэй эхийн _(Open Source)_ онлайн худалдааны _**plugin**_ юм.
   - Онлайн дэлгүүр ажиллуулахад зориулагдсан бараг бүх функцуудаар хангагдсан
     - Хялбар (beginner friendly), Төлбөрийн (PayPal, Stripe, Cash on delivery, Credit card...) олон сонголтуудтай
1. ### QPay.mn гэж юу вэ? [дэлгэрэнгүй](https://github.com/biligunb/qplugin/wiki/5-About-Qpay)
   - _QPay QR code_ уншуулж төлбөрөө хялбар, аюулгүй төлөх боломж
     - **QR code = Quick Response code:** мэдээллийг зурган хэлбэрт хадгалах арга
     - **Deep Link =** аппликэйшнийг зүгээр нээх биш, тодорхой нэг үйлдэл рүү чиглүүлдэг uniform resource identifier (URI) 
   - 5-хан секундэд төлбөрөө төлөх боломжтой
   - Онлайн худалдаа-д, SMS-р нэхэмжлэх, Интернэт банк ашиглаж болно
1. ### WordPress debug log
   - Хөгжүүлэлтийн үед debug хийхийн тулд
     - `/app/public/wp-config.php` файл дээр тохиргоог нэмэх
       ```
       /* Write debug log */
       define( 'WP_DEBUG', true );
       define( 'WP_DEBUG_LOG', true );
       define( 'WP_DEBUG_DISPLAY', true );
       ```
     - Үүний дараа шинээр үүсэх `/app/public/wp-content/debug.log` файлаас **log**-г харах боломжтой  
       ![image](https://user-images.githubusercontent.com/26878066/158323419-2a547b4c-79a5-4983-9856-672c2e488b50.png)
