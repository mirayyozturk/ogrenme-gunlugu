# SciPy ile Karma Tamsayılı Doğrusal Programlama

## Nerede karşılaştım?
Sakarya Üniversitesi Endüstri Mühendisliği bölümündeki bitirme projem kapsamında, farklı koşullar altında en uygun uçuş rotasının belirlenmesine yönelik bir optimizasyon çalışması yürütüyorum. Bu çalışma sırasında birden fazla alternatif arasından belirli bir amaca en uygun olanı seçebilmek için optimizasyon yöntemlerinden yararlanmam gerekti.

Özellikle farklı alternatiflerin karşılaştırılması ve belirli koşulların sağlanması gereken problemlerde, yalnızca matematiksel bir model oluşturmanın yeterli olmadığını fark ettim. Oluşturulan modelin bilgisayar ortamında çözülebilmesi de gerekiyordu.

Bu noktada Python'da optimizasyon problemlerinin çözümünde kullanılabilecek kütüphaneleri araştırırken SciPy ile karşılaştım. SciPy'nin içerisinde bulunan scipy.optimize modülünün, belirli amaçlar ve kısıtlar doğrultusunda en uygun çözümü bulmaya yönelik hazır fonksiyonlar sunduğunu öğrendim.

Özellikle karma tamsayılı doğrusal programlama problemlerinin çözümünde kullanılan milp() fonksiyonu dikkatimi çekti. Böylece SciPy kütüphanesinin optimizasyon problemlerini Python ortamında çözmek için nasıl kullanılabileceğini incelemeye başladım.

## Ne öğrendim?
SciPy, Python programlama dilinde bilimsel ve teknik hesaplamalar gerçekleştirmek amacıyla kullanılan bir kütüphanedir. Matematiksel işlemler, istatistik, doğrusal cebir, sayısal yöntemler ve optimizasyon gibi farklı alanlarda kullanılabilecek hazır fonksiyonlar sunar.

Python'da bazı bilimsel ve matematiksel işlemleri sıfırdan kodlamak yerine SciPy içerisinde bulunan fonksiyonlardan yararlanılabilir. Bu sayede daha önce geliştirilmiş yöntemler kullanılarak işlemler daha sistematik bir şekilde gerçekleştirilebilir.

SciPy kütüphanesinin optimizasyonla ilişkili bölümü scipy.optimize modülüdür. Bu modül, belirli bir amaca ulaşmak için farklı alternatiflerin değerlendirilmesini ve tanımlanan koşullara uygun çözümlerin bulunmasını sağlar.

Optimizasyon problemlerinde öncelikle bir amaç belirlenir. Bu amaç bir maliyetin en aza indirilmesi, bir kazancın en yüksek seviyeye çıkarılması veya mevcut kaynakların en verimli şekilde kullanılması olabilir. Daha sonra çözüm sırasında uyulması gereken koşullar ve sınırlar tanımlanır. Optimizasyon yöntemi, bu bilgiler doğrultusunda en uygun sonucu bulmaya çalışır.

MILP (Mixed-Integer Linear Programming), Türkçede karma tamsayılı doğrusal programlama olarak adlandırılır. Bu optimizasyon probleminde amaç fonksiyonu ve kısıtlar doğrusal olarak tanımlanır. Karar değişkenlerinin bir kısmının veya tamamının tamsayı olması gerekir. Karar değişkenlerinin yalnızca 0 ve 1 değerlerini alması da mümkündür. Bu tür değişkenler ikili karar değişkenleri olarak adlandırılır.

SciPy içerisindeki milp() fonksiyonu, karma tamsayılı doğrusal programlama problemlerini çözmek amacıyla kullanılır. Fonksiyona amaç fonksiyonu katsayıları, kısıtlar, değişken sınırları ve tamsayılılık bilgileri aktarılır. Böylece tanımlanan optimizasyon modeli bilgisayar ortamında çözülebilir.

Bu fonksiyonun kullanılabilmesi için optimizasyon probleminin bazı temel bileşenlerinin hazırlanması gerekir. Bunlar amaç fonksiyonu, karar değişkenleri ve kısıtlardır. SciPy'nin optimizasyon modülünde bu aşamalarda kullanılabilecek farklı fonksiyonlar bulunmaktadır:

- **milp():** Karma tamsayılı doğrusal programlama problemlerini çözmek için kullanılır. Optimizasyon modelinin temel bilgileri bu fonksiyona aktarılır. Fonksiyon, verilen amaç ve kısıtlar doğrultusunda en iyi çözümü bulmaya çalışır.
- **LinearConstraint():** Optimizasyon probleminde uyulması gereken doğrusal kısıtları tanımlamak için kullanılır. Bir problemin çözümünde yalnızca amaç fonksiyonunu en aza indirmek veya en yüksek seviyeye çıkarmak yeterli değildir. Çözümün belirlenen koşulları da sağlaması gerekir. Bu fonksiyon, söz konusu koşulların modele aktarılmasını sağlar.
- **Bounds():** Karar değişkenlerinin alabileceği alt ve üst sınırları belirlemek için kullanılır. Örneğin bir karar değişkeninin yalnızca 0 ile 1 arasında değer alması isteniyorsa bu sınırlar tanımlanabilir. Böylece optimizasyon sırasında değişkenlerin belirlenen aralığın dışına çıkması engellenir.

Bu fonksiyonların birlikte kullanılmasıyla bir optimizasyon problemi Python ortamında tanımlanabilir ve çözülebilir.

SciPy'nin NumPy kütüphanesiyle birlikte çalışması da bu süreçte önemlidir. NumPy, sayısal dizilerin ve matrislerin oluşturulması ve işlenmesi için kullanılır. SciPy'nin optimizasyon fonksiyonlarına aktarılacak amaç fonksiyonu katsayıları ve kısıtlar da NumPy dizileri ve matrisleri kullanılarak hazırlanabilir.

## Örnek
```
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

SciPy'nin optimizasyon problemlerinde nasıl kullanıldığını göstermek için bitirme projemde yer alan solve_min_fuel() fonksiyonundan yararlandım. Bu fonksiyonun temel amacı, önceden hazırlanmış bir uçuş ağında her segmente ait yakıt tüketimi değerlerini dikkate alarak uygun rotayı belirlemektir.

**1. Amaç fonksiyonunun hazırlanması:** `c = np.array([cost[arc] for arc in net.arcs])` satırında NumPy'nin array() fonksiyonundan yararlanılarak her uçuş segmentine ait yakıt tüketimi değerleri bir diziye aktarılır. Bu değerler amaç fonksiyonunun katsayılarını oluşturur. Böylece milp() fonksiyonuna hangi kararın ne kadar maliyet oluşturduğu bilgisi verilmiş olur. Modelin amacı, bu katsayıları dikkate alarak toplam yakıt tüketimini en aza indirmektir.

**2. Karar değişkenlerinin sınırlarının belirlenmesi:** Kodda kapalı segmentler için üst sınır 0, kullanılabilir segmentler için ise üst sınır 1 olarak belirlenir. Bounds() fonksiyonu ile bu üst sınırlar ve sıfırdan oluşan alt sınırlar optimizasyon modeline aktarılır. Böylece kapalı segmentlerin seçilmesi engellenirken kullanılabilir segmentlerin değerlendirilmesine izin verilir.

**3. Optimizasyon probleminin çözülmesi:** Bu bölümde milp() fonksiyonu çalıştırılır. Daha önce hazırlanan amaç fonksiyonu, kısıtlar, tamsayılılık bilgileri ve sınırlar fonksiyona aktarılır. Parametrelerin görevleri şöyledir:

- `c`: Amaç fonksiyonunun katsayılarını içerir.
- `constraints`: Optimizasyon modelinin uyması gereken koşulları içerir.
- `integrality`: Karar değişkenlerinin tamsayı olmasını sağlar.
- `bounds`: Karar değişkenlerinin alt ve üst sınırlarını belirler.

Bu örnekte `integrality=np.ones(n)` kullanımı bütün karar değişkenlerinin tamsayı olmasını sağlar. Değişkenlerin 0 veya 1 değerlerini alması ise Bounds() ile tanımlanan sınırlar sayesinde gerçekleşir. `constraints` içerisinde daha önce LinearConstraint() kullanılarak hazırlanmış doğrusal kısıtlar bulunmaktadır. Böylece optimizasyon işlemi yalnızca amaç fonksiyonuna göre değil, belirlenen koşullara uygun şekilde gerçekleştirilir.

Optimizasyon işlemi tamamlandığında sonuç `res` değişkeninde tutulur. `res.fun` elde edilen amaç fonksiyonu değerini, `res.x` ise karar değişkenlerinin çözüm değerlerini içerir.

## Kaynak
[SciPy – Scientific Computing Tools for Python](https://scipy.org/)

[SciPy – Optimization (scipy.optimize) Resmî Dokümantasyonu](https://docs.scipy.org/doc/scipy/reference/optimize.html)

[SciPy – Mixed-Integer Linear Programming (milp) Resmî Dokümantasyonu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.milp.html)

[SciPy – LinearConstraint Resmî Dokümantasyonu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.LinearConstraint.html)

[SciPy – Bounds Resmî Dokümantasyonu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.Bounds.html)
