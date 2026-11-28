# Real-Time Notification Service

Bir task başka bir kullanıcıya atandığında, ilgili kullanıcıya anlık bildirim gönderen bir notification sistemi.

## Proje Hakkında

Bu proje, kullanıcıların kendilerine atanan task'lar hakkında anlık bildirim almasını sağlayan bir notification servisidir.

Bir task başka bir kullanıcıya atandığında sistem otomatik olarak bir notification oluşturur. Kullanıcı online ise bildirimi anında alır. Online değilse bildirim saklanır ve kullanıcı daha sonra bildirimlerine erişebilir.

Kullanıcılar kendilerine gelen bildirimleri görüntüleyebilir, okunmamış bildirimlerini takip edebilir ve bildirimleri okundu olarak işaretleyebilir.

## Nasıl Çalışır?

- Bir task başka bir kullanıcıya atanır.
- Sistem, task'ın atandığı kullanıcı için notification oluşturur.
- Kullanıcı online ise notification anında iletilir.
- Kullanıcı offline ise notification saklanır.
- Kullanıcı daha sonra bildirimlerini görüntüleyebilir ve okundu olarak işaretleyebilir.

## Özellikler

- Anlık bildirim gönderimi.
- Offline kullanıcılar için bildirimlerin saklanması.
- Bildirimleri listeleme.
- Okunmamış bildirimleri takip etme.
- Bildirimleri okundu olarak işaretleme.
- Sayfalı bildirim listeleme.

Bu proje Rust ile geliştirilmiştir.
