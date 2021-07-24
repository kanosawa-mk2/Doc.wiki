**ロアーキャメル変換**  
`=LOWER(LEFT(D2,1))&MID(SUBSTITUTE(PROPER(D2),"_",""),2,LEN(D2))`

**アッパーキャメル変換**  
`=SUBSTITUTE(PROPER(B4),"_","")`


**自動採番**  
`=IF(B1<>"",COUNTIF(B$1:B1,"*"),"")`

