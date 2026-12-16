# fork() ve Copy-on-Write

## Nerede karşılaştım?

`fork()` syscall'ı ile ilk olarak "container runtime" yazarken karşılaştım.
Konteyner işleminin programdan ayrılması gerekliydi, bunu da `fork()` ile sağladım.

## Ne öğrendim?

`fork()`; yeni işlemi, çağıran işlemi çoğaltarak üretir. Yeni işlem, "çocuk" işlemdir.
Çağıran işlem ise "ebeveyn" işlemdir. Tam `fork()` anında çocuk ve ebeveyn işlem birbirinden
bağımsız hale gelir, belleğe yazdıkları yalnızca kendi bellek bölgelerini etkiler.

`fork()`'u denemeden önce hem çocuk hem ebeveyn işlemde bellek adreslerinin birbirinden farklı olacağını
düşündüm, sonrasında yaptığım deneylerle hem haklı hem haksız olduğumu gördüm. Haksız olduğum kısım:
`fork()` sonrasında hem ebeveyn hem çocuk işlemde bellek adresleri aynı çıktı. Sonrasında garip bir
soru ile karşılaştım: Eğer iki işlemde de adresler aynıysa iki işlemde `x` nasıl farklı değerler
alabiliyor?

Bu sorunun cevabı da beni haklı olduğum kısma götürdü. Aslında bellek, fiziksel ve sanal adres olmak
üzere iki tür adres gösterimine sahiptir. Bellek, daha kolay yönetilebilmesi için (genelde) 4096
byte'lık alt parçalara bölünür ve bu parçalarla yönetilir. Bu parçaların her birine "page" denir. İşte bu
fiziksel-sanal bellek haritalarının takibini ise "page table" adı verilen yapılar sağlıyor. Bu page
table'lar çekirdek tarafından yönetilir, adres dönüşümünü ise CPU yapar. Her işlemin kendisine ait page
table'ı bulunur, bu sayede birbirinden farklı işlemler aynı sanal bellek adreslerine sahip olabiliyor.

`fork()`'tan hemen sonra çocuk ve ebeveyn işlem aynı fiziksel bellek bölgesinden faydalanıyor.
`fork()` sonrasında ilgili bellek, page table kayıtlarında salt okunur hale getiriliyor.
Bu iki işlemden herhangi birisi bu salt okunur olarak işaretlenen bellek bölgesine herhangi bir şekilde yazma
işlemi yapmaya çalışınca CPU salt-okunur bellek bölgesine yazma girişiminden ötürü hata (exception)
üretir, sonra çekirdek bunu "ele alıp" (handling) önce yeni page ayırır, sonra yeni page'e eski page'in içeriğini
kopyalar, en son yazan işlemin page table'ını yeni page'i gösterecek biçimde güncelliyor.
Bu mekanizma Copy-on-Write (yazmada kopyala) olarak isimlendiriliyor. Bu mekanizmanın varlığı
sayesinde `fork()`'un bellek maliyeti çok ucuzluyor çünkü bellek içeriği değil belleği işaret eden page table
kayıtları kopyalanıyor.

## Örnek

```c
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int x = 10;

    pid_t child_pid = fork();

    if (child_pid == -1) {
        perror("fork");
        return 1;
    }

    if (!child_pid) {
        // child
        x = 99;
        printf("child: x: %d, x addr: %p\n", x, (void *)&x);
    } else if (child_pid > 0) {
        // parent
        int ret = wait(NULL);
        if (ret == -1) {
            perror("wait");
            return 1;
        }

        printf("parent: x: %d, x addr: %p\n", x, (void *)&x);
    }

    return 0;
}
```

Program çıktısı:

```
child: x: 99, x addr: 0x7fff8eef2c14
parent: x: 10, x addr: 0x7fff8eef2c14
```

## Kaynak

[`fork() man sayfası`](https://www.man7.org/linux/man-pages/man2/fork.2.html)
