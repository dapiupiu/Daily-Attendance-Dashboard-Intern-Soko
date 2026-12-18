# Rumus Fact_Harian (A1)

```text
=ARRAYFORMULA(LET(
r,FILTER(Kunci!A2:E,Kunci!A2:A<>""),
nm,INDEX(r,0,1),
tg,INDEX(r,0,5),
jml,COUNTIFS(Data_Clean!$B:$B,nm,Data_Clean!$C:$C,tg),
ok,COUNTIFS(Data_Clean!$B:$B,nm,Data_Clean!$C:$C,tg,Data_Clean!$E:$E,0),
had,IF(jml>0,1,0),
tlt,IF((jml>0)*(ok=0),1,0),
jam,IF(jml>0,IFERROR(SUMIFS(Data_Clean!$D:$D,Data_Clean!$B:$B,nm,Data_Clean!$C:$C,tg)/jml,""),""),
md,IF(jml>0,IFERROR(SUMIFS(Data_Clean!$F:$F,Data_Clean!$B:$B,nm,Data_Clean!$C:$C,tg)/jml,""),""),
fin,IF((tg<TODAY())+(HOUR(NOW())>=Setting!$B$2)>0,1,0),
{{"Tanggal","Nama","Divisi","Jabatan","Batch","Submit","Hadir","Terlambat","Tepat_Waktu","Jam_Submit","Mood","Final","Status"};
{tg,
VLOOKUP(nm,{Roster!$G$2:$G$100,Roster!$A$2:$A$100},2,FALSE),
VLOOKUP(nm,{Roster!$G$2:$G$100,Roster!$B$2:$B$100},2,FALSE),
VLOOKUP(nm,{Roster!$G$2:$G$100,Roster!$C$2:$C$100},2,FALSE),
VLOOKUP(nm,{Roster!$G$2:$G$100,Roster!$D$2:$D$100},2,FALSE),
jml,had,tlt,had-tlt,jam,md,fin,
IF(had=0,IF(fin=1,"Tidak Hadir","Belum Mengisi"),IF(tlt=1,"Terlambat","Tepat Waktu"))}}))