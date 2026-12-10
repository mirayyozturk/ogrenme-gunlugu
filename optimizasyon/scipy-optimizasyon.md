## Python'da SciPy Kütüphanesi ile Optimizasyon

## Nerede karşılaştım?

Endüstri Mühendisliği bölümündeki bitirme projem kapsamında, farklı koşullar altında en uygun uçuş rotasının belirlenmesine yönelik bir optimizasyon çalışması yürütüyorum. Bu çalışma sırasında birden fazla alternatif arasından belirlenen kısıtlara göre en uygun olan rotayı seçebilmek için optimizasyon yöntemlerinden yararlanmam gerekti.

Özellikle farklı alternatiflerin karşılaştırılması ve belirli koşulların sağlanması gereken problemlerde, yalnızca matematiksel bir model oluşturmanın yeterli olmadığını fark ettim. Oluşturulan modelin bilgisayar ortamında çözülebilmesi de gerekiyordu.

Bu noktada Python'da optimizasyon problemlerinin çözümünde kullanılabilecek kütüphaneleri araştırırken SciPy ile karşılaştım. SciPy'nin içerisinde bulunan `scipy.optimize` modülünün, belirli amaçlar ve kısıtlar doğrultusunda en uygun çözümü bulmaya yönelik hazır fonksiyonlar sunduğunu öğrendim.

Özellikle karma tamsayılı doğrusal programlama problemlerinin çözümünde kullanılan `milp()` fonksiyonu projemde kullanabileceğim bir fonksiyondu. Böylece SciPy kütüphanesinin optimizasyon problemlerini Python ortamında çözmek için nasıl kullanılabileceğini öğrenmeye başladım.

## Ne öğrendim?

SciPy, Python programlama dilinde bilimsel ve teknik hesaplamalar gerçekleştirmek amacıyla kullanılan bir kütüphanedir. Matematiksel işlemler, istatistik, doğrusal cebir, sayısal yöntemler ve optimizasyon gibi farklı alanlarda kullanılabilecek hazır fonksiyonlar sunmaktadır.

Python'da bazı bilimsel ve matematiksel işlemleri sıfırdan kodlamak yerine SciPy içerisinde bulunan fonksiyonlardan yararlanılabilir. Bu sayede daha önce geliştirilmiş yöntemler kullanılarak işlemler daha sistematik bir şekilde gerçekleştirilmesi sağlanabilir.

SciPy kütüphanesinin optimizasyonla ilişkili bölümü `scipy.optimize` modülüdür. Bu modül, belirli bir amaca ulaşmak için farklı alternatiflerin değerlendirilmesini ve tanımlanan koşullara uygun çözümlerin bulunmasını sağlamaktadır.

Optimizasyon problemlerinde öncelikle bir amaç belirlenmektedir. Bu amaç bir maliyetin en aza indirilmesi, bir kazancın/ karın en yüksek seviyeye çıkarılması veya mevcut kaynakların en verimli şekilde kullanılması olabilir. Daha sonra çözüm sırasında uyulması gereken koşullar ve kısıtlar tanımlanmaktadır. Optimizasyon yöntemi, bu bilgiler doğrultusunda en uygun sonucu bulmaya çalışır.

Örneğin üretim planlamasında toplam maliyeti en aza indirmek, taşıma faaliyetlerinde en uygun dağıtım planını belirlemek veya belirli kısıtlar altında kaynakları dağıtmak için optimizasyon yöntemlerinden yararlanılmaktadır.

**MILP (Mixed-Integer Linear Programming)**, Türkçede karma tamsayılı doğrusal programlama olarak adlandırılmaktadır. Bu optimizasyon probleminde amaç fonksiyonu ve kısıtlar doğrusal olarak tanımlanır. Karar değişkenlerinin bir kısmının veya tamamının tamsayı olması gerekmaktedir. Karar değişkenlerinin yalnızca 0 ve 1 değerlerini alması da mümkündür. Bu tür değişkenler ikili karar değişkenleri olarak adlandırılır.

SciPy içerisindeki `milp()` fonksiyonu, karma tamsayılı doğrusal programlama problemlerini çözmek amacıyla kullanılır. Fonksiyona amaç fonksiyonu katsayıları, kısıtlar, değişken sınırları ve tamsayılılık bilgileri aktarılır. Böylece tanımlanan optimizasyon modeli bilgisayar ortamında çözülebilir.

Bu fonksiyonun kullanılabilmesi için optimizasyon probleminin bazı temel bileşenlerinin hazırlanması gerekir. Bunlar amaç fonksiyonu, karar değişkenleri ve kısıtlardır.

SciPy'nin optimizasyon modülünde bu aşamalarda kullanılabilecek farklı fonksiyonlar bulunmaktadır:

**1. `milp()` fonksiyonu**

Karma tamsayılı doğrusal programlama problemlerini çözmek için kullanılır. Optimizasyon modelinin temel bilgileri bu fonksiyona aktarılır. Fonksiyon, verilen amaç ve kısıtlar doğrultusunda en iyi çözümü bulmaya çalışır.

**2. `LinearConstraint()` fonksiyonu**

Optimizasyon probleminde uyulması gereken doğrusal kısıtları tanımlamak için kullanılır. Bir problemin çözümünde yalnızca amaç fonksiyonunu en aza indirmek veya en yüksek seviyeye çıkarmak yeterli değildir. Çözümün belirlenen koşulları da sağlaması gerekir. Bu fonksiyon, söz konusu koşulların modele aktarılmasını sağlar.

**3. `Bounds()` fonksiyonu**

Karar değişkenlerinin alabileceği alt ve üst sınırları belirlemek için kullanılır. Örneğin bir karar değişkeninin yalnızca 0 ile 1 arasında değer alması isteniyorsa bu sınırlar tanımlanabilir. Böylece optimizasyon sırasında değişkenlerin belirlenen aralığın dışına çıkması engellenir.

Bu fonksiyonların birlikte kullanılmasıyla bir optimizasyon problemi Python ortamında tanımlanabilir ve çözülebilir.

SciPy'nin NumPy kütüphanesiyle birlikte çalışması da bu süreçte önemlidir. NumPy, sayısal dizilerin ve matrislerin oluşturulması ve işlenmesi için kullanılmaktadır. SciPy'nin optimizasyon fonksiyonlarına aktarılacak amaç fonksiyonu katsayıları ve kısıtlar da NumPy dizileri ve matrisleri kullanılarak hazırlanabilir.

Bu konu açısından dikkat edilmesi gereken önemli bir nokta, optimizasyonun yalnızca en iyi sonucu bulmaktan ibaret olmadığıdır. Öncelikle problemin doğru tanımlanması, karar değişkenlerinin belirlenmesi, amacın oluşturulması ve çözümün uyması gereken kısıtların hazırlanması gerekir. SciPy ise bu şekilde oluşturulan matematiksel optimizasyon modellerinin Python üzerinden çözülebilmesini sağlayan bir araçtır.


## Örnek

SciPy kütüphanesinin optimizasyon problemlerinde nasıl kullanıldığını göstermek için bitirme projemde yer alan `solve_min_fuel()` fonksiyonundan yararlandım.

Bu fonksiyonun temel amacı, önceden hazırlanmış bir uçuş ağında her segmente ait yakıt tüketimi değerlerini dikkate alarak uygun rotayı belirlemektir. Bu örnekte özellikle SciPy'nin `milp()`, `LinearConstraint()` ve `Bounds()` fonksiyonlarının optimizasyon modelindeki görevlerini inceleyeceğim.

Kullandığım kodun optimizasyonla ilgili temel bölümü aşağıdaki gibidir:

```python
# Amaç fonksiyonunun hazırlanması
c = np.array([cost[arc] for arc in net.arcs])

# Karar değişkenlerinin sınırlarının belirlenmesi
ub = np.array([
    0.0 if arc in closed else 1.0
    for arc in net.arcs
])

bounds = Bounds(np.zeros(n), ub)

# Optimizasyon probleminin çözülmesi
res = milp(
    c=c,
    constraints=constraints,
    integrality=np.ones(n),
    bounds=bounds
)
```

**Kodun çalışma aşamaları:**

**1. Amaç fonksiyonunun hazırlanması**

```python
c = np.array([cost[arc] for arc in net.arcs])
```

Bu satırda NumPy'nin `array()` fonksiyonundan yararlanılarak her uçuş segmentine ait yakıt tüketimi değerleri bir diziye aktarılır. Bu değerler optimizasyon modelinde amaç fonksiyonunun katsayılarını oluşturur.

Böylece `milp()` fonksiyonuna hangi kararın ne kadar maliyet oluşturduğu bilgisi verilmiş olur. Modelin amacı, bu katsayıları dikkate alarak toplam yakıt tüketimini en aza indirmektir.

**2. Karar değişkenlerinin sınırlarının belirlenmesi**

```python
ub = np.array([
    0.0 if arc in closed else 1.0
    for arc in net.arcs
])

bounds = Bounds(np.zeros(n), ub)
```

Bu bölümde karar değişkenlerinin alabileceği değerler sınırlandırılır.

Kodda kapalı segmentler için üst sınır 0, kullanılabilir segmentler için ise üst sınır 1 olarak belirlenir. `Bounds()` fonksiyonu ile bu üst sınırlar ve sıfırdan oluşan alt sınırlar optimizasyon modeline aktarılır.

Böylece kapalı segmentlerin seçilmesi engellenirken kullanılabilir segmentlerin değerlendirilmesine izin verilir.

**3. Optimizasyon probleminin çözülmesi**

```python
res = milp(
    c=c,
    constraints=constraints,
    integrality=np.ones(n),
    bounds=bounds
)
```

Bu bölümde SciPy kütüphanesindeki `milp()` fonksiyonu çalıştırılır. Daha önce hazırlanan amaç fonksiyonu, kısıtlar, değişkenlerin tamsayılılık bilgileri ve sınırları fonksiyona aktarılır.

Burada kullanılan parametrelerin görevleri şöyledir:

- `c`: Amaç fonksiyonunun katsayılarını içerir.
- `constraints`: Optimizasyon modelinin uyması gereken koşulları içerir.
- `integrality`: Karar değişkenlerinin tamsayı olmasını sağlar.
- `bounds`: Karar değişkenlerinin alt ve üst sınırlarını belirler.

Bu örnekte `integrality=np.ones(n)` kullanımı bütün karar değişkenlerinin tamsayı olmasını sağlar. Değişkenlerin 0 veya 1 değerlerini alması ise `Bounds()` ile tanımlanan sınırlar sayesinde gerçekleşir.

`constraints` içerisinde daha önce `LinearConstraint()` kullanılarak hazırlanmış doğrusal kısıtlar bulunmaktadır. Böylece optimizasyon işlemi yalnızca amaç fonksiyonuna göre değil, belirlenen koşullara uygun şekilde gerçekleştirilir.

Optimizasyon işlemi tamamlandığında sonuç `res` değişkeninde tutulur. `res.fun` elde edilen amaç fonksiyonu değerini, `res.x` ise karar değişkenlerinin çözüm değerlerini içerir.

Bu örnek sayesinde SciPy kütüphanesinin optimizasyon problemlerini çözmek için nasıl kullanılabildiğini ve farklı fonksiyonların aynı model içerisinde nasıl birlikte çalıştığını görmüş oldum.


## Kaynaklar

1. [SciPy – Scientific Computing Tools for Python](https://scipy.org/)

2. [SciPy – Optimization (scipy.optimize) Resmî Dokümantasyonu](https://docs.scipy.org/doc/scipy/reference/optimize.html)

3. [SciPy – Mixed-Integer Linear Programming (milp) Resmî Dokümantasyonu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.milp.html)

4. [SciPy – LinearConstraint Resmî Dokümantasyonu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.LinearConstraint.html)

5. [SciPy – Bounds Resmî Dokümantasyonu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.Bounds.html)
