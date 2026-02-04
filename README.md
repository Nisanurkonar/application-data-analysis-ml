# application-data-analysis-ml
Makine öğrenmesi kullanılarak müşteri davranış analizi ve churn tahmini
Proje Hakkında

Bu projede, müşteri verileri analiz edilerek müşterilerin hizmeti bırakma (churn) olasılığı makine öğrenmesi yöntemleri kullanılarak tahmin edilmiştir. Projenin amacı, müşteri davranışlarını inceleyerek işletmelerin müşteri kaybını önceden tespit etmesine yardımcı olmaktır.

Bu çalışma kapsamında Telco Customer Churn veri seti kullanılmış ve sınıflandırma problemi olarak ele alınmıştır.

Veri Seti

Bu projede kullanılan veri seti:

Telco Customer Churn Dataset

Veri seti, bir telekomünikasyon şirketine ait müşteri bilgilerini içermektedir. Müşterilerin demografik bilgileri, hizmet kullanım detayları ve abonelik bilgileri yer almaktadır.

Kullanılan Özellikler

Cinsiyet

Yaşlı müşteri bilgisi

Evli olma durumu

Hizmet süresi

İnternet hizmeti

Ek hizmetler

Sözleşme türü

Ödeme yöntemi

Aylık ücret

Toplam ödeme miktarı

Hedef Değişken

Churn değişkeni müşterinin hizmeti bırakıp bırakmadığını göstermektedir.

0 : Müşteri hizmeti bırakmamış

1 : Müşteri hizmeti bırakmış

Kullanılan Teknolojiler

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

Google Colab

Proje Aşamaları
1. Veri Yükleme

Veri seti Pandas kütüphanesi kullanılarak projeye dahil edilmiştir ve veri yapısı incelenmiştir.

2. Veri Ön İşleme

Bu aşamada veri seti model eğitimi için uygun hale getirilmiştir.

Gereksiz sütunlar kaldırılmıştır

Eksik veri kontrolü yapılmıştır

Kategorik veriler sayısal formata dönüştürülmüştür

Sayısal veriler ölçeklendirilmiştir

3. Model Geliştirme

Müşteri terk tahmini için Logistic Regression algoritması kullanılmıştır. Veri seti eğitim ve test verisi olarak ikiye ayrılmıştır.

4. Model Değerlendirme

Model performansı aşağıdaki metrikler ile değerlendirilmiştir:

Accuracy

Confusion Matrix

Classification Report

Proje Sonucu

Geliştirilen model, müşteri terk durumunu başarılı şekilde tahmin edebilmektedir. Bu sonuç, müşteri davranış analizinin işletmeler açısından önemli bir karar destek aracı olabileceğini göstermektedir.

Projenin Amacı

Bu proje, makine öğrenmesi tekniklerinin müşteri analizi ve iş zekası uygulamalarında kullanımını göstermek amacıyla geliştirilmiştir. Aynı zamanda veri analizi, veri ön işleme ve model geliştirme süreçlerinde pratik deneyim kazanılması hedeflenmiştir.

Geliştirilebilecek Alanlar

Farklı makine öğrenmesi algoritmalarının denenmesi

Model performansının artırılması

Özellik seçimi yöntemlerinin uygulanması

Gerçek zamanlı veri ile model entegrasyonu

Geliştirici

Nisa Konar
Konya Teknik Üniversitesi
Yapay Zeka ve Makine Öğrenmesi Bölümü Öğrencisi
