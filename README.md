# Insertion_Sort_Projesi.Patika
Veri Yapıları ve Algoritma Projesi

Proje 1

[22,27,16,2,18,6] -> Insertion Sort

1.)  Yukarı verilen dizinin sort türüne göre aşamalarını yazınız.
----------------------------------------------------------------------------------------
2.)  Big-O gösterimini yazınız.
----------------------------------------------------------------------------------------
3.)  Time Complexity: Dizi sıralandıktan sonra 18 sayısı aşağıdaki case'lerden hangisinin kapsamına girer? Yazınız
    
    Average case: Aradığımız sayının ortada olması
    Worst case: Aradığımız sayının sonda olması
    Best case: Aradığımız sayının dizinin en başında olması.
----------------------------------------------------------------------------------------
4.) [7,3,5,8,2,9,4,15,6] dizisinin Selection Sort'a göre ilk 4 adımını yazınız.
----------------------------------------------------------------------------------------

#ÇÖZÜM

-----------------------------------------------------------------------------------------
1.)  ilk başta 22 değişmez.              --->          [22,27,16,2,18,6] 
     ikinci aşama 27 değişmez.           --->          [22,27,16,2,18,6] 
     üçüncü aşama 16 en başa gelir.      --->          [16,22,27,2,18,6] 
     dördüncü aşama 2 en başa gelir.     --->          [2,16,22,27,18,6] 
     beşinci aşama 18 16nın yanına gelir.--->          [2,16,18,22,27,6] 
     altıncı aşama 6, 2nin yanına gelir. --->          [2,6,16,18,22,27] 
     
2.) Sıralı hali n'dir.
    Sırasız hali(karışık dizi) n^2 'dir.

3.) Dizi sıralandıktan sonra  [2,6,16,18,22,27] böyle gözüküyor.Bu sebeple Avarage Case olur.


4.)
Başlangıç dizimiz:
[7, 3, 5, 8, 2, 9, 4, 15, 6]

Birinci aşama [2, 3, 5, 8, 7, 9, 4, 15, 6]
İkinci Aşama [2, 3, 5, 8, 7, 9, 4, 15, 6]
Üçüncü Aşama [2, 3, 4, 8, 7, 9, 5, 15, 6]
Dördüncü Aşama [2, 3, 4, 5, 7, 9, 8, 15, 6]

#kalan adımları ise;
. [2, 3, 4, 5, 6, 9, 8, 15, 7]
.  [2, 3, 4, 5, 6, 7, 8, 15, 9]
.   [2, 3, 4, 5, 6, 7, 8, 15, 9]
.    [2, 3, 4, 5, 6, 7, 8, 9, 15]
.

