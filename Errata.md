* R入門　テキスト　62ページ　データフレームの読込み(1)
    * 誤　cancer <- read.table("lung_cancer.txt", sep="\t", header=T row.names=1)
    * 正　cancer <- read.table("lung_cancer.txt", sep="\t", header=T, row.names=1)
* 演習問題　解答・解説　2ページ目　復習問題2：R入門　3(b) 　
    * 誤　10.07379
    * 正　11.44719
* 演習問題　解答・解説　3ページ目　6.
    * 誤　expr <- cancer[,6:11]
    * 正　expr <- cancer[,5:10]
* 演習問題　解答・解説　4ページ目　復習問題4　NGS基本ツール
    * 誤　samtools view eco_ex_sorted.bam chr:377-2799
    * 正　samtools view eco_ex_sorted.bam chr:337-2799　（277リード）