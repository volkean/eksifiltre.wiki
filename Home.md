# Welcome to the eksifiltre wiki!

eksisozluk.com'a girdiğimizde görmek istemediğimiz başlıkları dom'dan çıkaracak bir eklenti düşünüyorum.
belki sol frame'i komple custom bir menüye dönüştürebiliriz.
storage olarak browser'ı kullanabiliriz ya da her yerden erişilebilir olsun dersek cloud'da tutabiliriz.

## çalışma mantığı 
çalışma mantığı olarak hangisi daha iyi olur bilmiyorum. t0 anında siteye girildiğinde sol frame'deki başlıkları db'ye aktarıp özelleştirilmiş sol frame'i db'den getirebiliriz. kullanıcının gizlenmesini istediği başlığın yanında bir çarpı işareti çıkarıp db'de gizli diye işaretleyebiliriz. böylece gün içinde siteye tekrar girdiğinde aynı başlığı tekrar görmeyecek. yalnız güncel başlıkları üstte göstermek gerekecek. bunun için db'yi güncellerken güncelleme tarihlerini de güncellemek lazım. bu tarihe göre sıralayarak ekrana çıkarabiliriz. bu arada /basliklar/gundem?p=2 de var. onu da hesaba katmak gerek.

## yapay zeka desteği
bir sonraki aşamada belirli özelliklere sahip başlıkları otomatik filtreleyebiliriz. ücretsiz bir yapay zeka apisi var mı bilmiyorum fakat varsa entegre edilebilir.

