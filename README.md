# bor-d-ngs-report
# Анализ WGS-данных образца HG001 (NA12878)

**Выполнила:** Степанищева Таисия Павловна, группа 3.4.31, МБФ РНИМУ им. Н.И. Пирогова  
**Преподаватель:** Задорожный Антон Дмитриевич

## Пайплайн
- QC: FastQC + MultiQC (тримминг Cutadapt не применялся, адаптеры <2%)
- Картирование: HISAT2 (`--no-spliced-alignment`), референс GRCh38 (`GCF_000001405.26`)
- Постобработка BAM: `samtools merge`, `sort -n`, `fixmate -m`, `sort`, `markdup -r`, `index`, `quickcheck`
- Variant calling: FreeBayes (`-p 2`)
- Нормализация/фильтрация: `bcftools annotate --rename-chrs`, `bcftools norm -m -any`, `bcftools view -i 'QUAL>10'`, `PASS`
- Валидация: `bcftools isec -c none -R HG001_GRCh38_1_22_v4.2.1_benchmark.bed` против GIAB

## Результаты
- HISAT2: 94.42% картированных прочтений (исходно)
- `final.bam`: 239 072 697 записей (215 912 577 primary + 23 160 120 secondary), 0 дубликатов, 203 943 756 properly paired (97.23%)
- Qualimap: 97.15% primary mapped, mean coverage 9.66x, GC 39.76%, insert size median ~555 п.н.
- FreeBayes: 5 589 264 сырых варианта → 4 135 485 после QUAL>10 → 1 698 250 PASS
- GIAB: TP = 3 247 496, FP = 81 061, FN = 504 186
- **Precision = 97.56%, Recall = 86.56%, F1 = 91.73%**

## Файлы
- [Отчёт (DOCX)](NGS_kollok/otchet_NGS_StepanichevaTP_3431.docx)
- [Отчёт (PDF)](NGS_kollok/otchet_NGS_StepanichevaTP_3431.docx)
- [MultiQC отчёт](NGS_kollok/MultiQS.html)
- [Qualimap отчёт (архив)](NGS_kollok/qualimap_report.tar.gz)
- [Вывод терминала / доказательства](NGS_kollok/evidence_final.txt)
