# YouTube Trending Data: Engagement və Korrelyasiya Analizi

## 1. Data Overview
Analizdə ABŞ-da YouTube trendinə düşən videoların məlumatı istifadə olunub.
- USvideos.csv: 40949 sətir, 16 sütun
- US_category_id.json: kateqoriya ID və adları
- Məqsəd: video engagement-ini, kateqoriyaları və yayım günlərini araşdırmaq

## 2. Data Inspection
- Ölçü, ilk sətirlər, boş dəyərlər və data tipləri yoxlanıldı
- description sütununda 570 boş dəyər var

## 3. Data Cleaning
- JSON-dan category_name sütunu əlavə edildi
- trending_date və publish_time datetime tipinə çevrildi, UTC işarəsi silindi
- Hər video_id-nin ilk trend görünüşü saxlanıldı: 6351 sətir qaldı
- description analizdə istifadə olunmadığı üçün boş dəyərlərə toxunulmadı

## 4. Metodologiya
- engagement_rate = (likes + dislikes + comment_count) / views × 100
- like_rate = likes / views × 100
- days_to_trend = trending_date - publish_time (gün)
- Göstəricilər arasında Pearson korrelyasiyası hesablandı
- Kateqoriyalar üzrə orta views, engagement_rate və like_rate hesablandı
- Yayım günləri üzrə orta views müqayisə edildi
- Top 10 videonun kateqoriyası və days_to_trend göstəricisi araşdırıldı

## 5. Vizuallar və nəticələr

### Korrelyasiya heatmap
- likes və comment_count: 0.81
- views və likes: 0.76
- dislikes və comment_count: 0.68
- views və comment_count: 0.60
- views və engagement_rate: 0.06 (demək olar, əlaqə yoxdur)
- days_to_trend digər göstəricilərlə çox zəif əlaqəlidir (-0.10 ilə -0.01 arası)

### Kateqoriya üzrə bar chart-lar
- Music: ən yüksək orta views (1,387,621), engagement_rate (8.23%) və like_rate (7.40%)
- Orta views üzrə növbəti yerlər: Gaming (1,211,844), Nonprofits & Activism (1,025,217)
- Engagement üzrə növbəti yerlər: Howto & Style (5.97%), Comedy (5.69%)
- Ən aşağı engagement: Sports (2.04%), Autos & Vehicles (2.25%)
- Ən aşağı orta views: Travel & Events (241,511)

### Yayım günü (boxplot və orta views)
- Ən yüksək orta views: Friday (894,334), sonra Sunday (859,492)
- Ən aşağı orta views: Wednesday (677,739)

### Top 10 video
- 6 video Music, 4 video Entertainment kateqoriyasındadır
- days_to_trend 0 ilə 6 gün arasında dəyişir

## 6. Bonus
25% və 75% kvantilləri ilə iki qrup ayrıldı:
- Passive viewers (yüksək views, aşağı engagement): 333 video
- Niche loyal audience (aşağı views, yüksək engagement): 352 video

Views və engagement_rate münasibəti kateqoriyalara görə rənglənmiş scatter plot ilə göstərildi.

## 7. Business Insights

1. Music kateqoriyası ən yüksək performans göstərir.
Music kateqoriyası həm orta baxış sayına (1.38M), həm də engagement rate-ə (8.23%) görə liderdir. Buna görə media komandaları bu kateqoriyada daha çox kontent istehsal etməyi və uğurlu formatları araşdırmağı nəzərdən keçirə bilərlər.
2. Yüksək baxış sayı yüksək engagement demək deyil.
Views və engagement_rate arasında korrelyasiya cəmi 0.06-dır. Bu onu göstərir ki, çox baxış alan videolar mütləq izləyicilərdən daha çox qarşılıqlı əlaqə almır. Kontent yaradıcıları baxış sayı ilə yanaşı engagement göstəricilərini də izləməlidirlər.
3. Yayım günü video performansına təsir edə bilər.
Cümə günü yayımlanan videolar ən yüksək orta baxış sayına (894,334) malikdir. Çərşənbə günü isə bu göstərici ən aşağıdır (677,739). Buna görə cümə günü paylaşım etmək sınaqdan keçirilə biləcək strategiyadır.
4. Top 10 videoda Music və Entertainment üstünlük təşkil edir.
Ən çox baxış alan 10 videodan 6-sı Music, 4-ü Entertainment kateqoriyasındadır. Bu, həmin kateqoriyaların yüksək baxış potensialına malik olduğunu göstərir.
5. İzləyici davranışını anlamaq üçün like və comment göstəriciləri birlikdə izlənməlidir.
Likes və comment_count arasında 0.81 güclü müsbət korrelyasiya var. Bu, daha çox bəyənmə alan videoların adətən daha çox şərh də aldığını göstərir. Kontent yaradıcıları izləyici müzakirəsini təşviq edən mövzulara və formatlara diqqət yetirə bilərlər.


## 8. Conclusion
Music kateqoriyası həm orta baxış, həm də engagement üzrə liderdir. Baxış sayı like və şərh sayı ilə güclü əlaqəli olsa da, engagement_rate ilə demək olar əlaqəli deyil. Bu nəticələr yalnız trendə düşən videolara aiddir və səbəb-nəticə əlaqəsi göstərmir.