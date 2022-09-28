# Welcome to the TIL wiki!

# 22.9.16 Do it! R - Data Analysis

# 03-1 변하는 수, '변수'이해하기

1. 여러 값으로 구성된 변수 만들기( c, seq, by )
* var1 <- c(1, 2, 5, 7, 8) ; 숫자 5개로 구성된 var1 변수 생성 -> c()
* var2 <- c(1:5) ; 1~5까지 연속된 값으로 var2 변수 생성 -> 결과 int [1:5] 1 2 3 4 5
* var3 <- seq(1,5) ; 1~5까지 연속 값으로 var3 생성 -> seq() 결과 int [1:5] 1 2 3 4 5
* var4 <- seq(1,10,by=2) ; 1~10까지, 2간격 연속 값으로 var4 생성 -> 결과 num [1:5] 1 3 5 7 9
* var5 <- seq(1,10,by=3) ; 1~10까지, 3간격 연속 값으로 var5 생성 -> 결과 num [1:4] 1 4 7 10
* var5 <- seq(1,11,by=3) ; 1~11까지, 3간격 연속 값으로 var5 생성 -> 결과 num [1:4] 1 4 7 10
* var5 <- seq(1,11,by=3) ; 1~13까지, 3간격 연속 값으로 var5 생성 -> 결과 num [1:5] 1 4 7 10 13

2. 변수 연산 ( 변수에 숫자 일괄 계산, 변수+변수 계산 가능 )
* var1 + 1 ; var1 1 2 5 7 8 ->   3  4  7  9 10 로 연산, 단 var1이 변하지는 않음
* var6 = var1 + var2 ; var1 {num 1 2 5 7 8} + var2 {int [1:5] 1 2 3 4 5} -> var6 num [1:5] 2 4 8 11 13

3. 문자로 된 변수 만들기(str, " " 처리)
* str1 <- "a" #글자 하나
* str2 <- "text" #여러 글자
* str3 <- "Hello World!" #여러 단어
* str4 <- c("a","b","c") # c() 로 여러 개 데이터 저장 가능 -> chr [1:3] "a" "b" "c"
* str5 <- c("Hello!", "World", "is", "good!") -> chr [1:4] "Hello!" "World" "is" "good!"
* 문자 변수는 연산 불가, 문자처리기능을 갖는 함수 이용해야 한다.

# 03-2 마술 상자 같은 '함수' 이해하기

1. 숫자를 다루는 함수 이용하기
* x <- c(1,2,3) 숫자형 변수 생성 
* mean(x), max(x), min(x) #함수적용 (평균, 최대값, 최소값)

2. 문자를 다루는 함수 이용하기
* str5 # 위에서 만든 str5 chr [1:4] "Hello!" "World" "is" "good!"
* paste(str5, collapse=",")

# 03-3 함수 꾸러미, "패키지" 이해하기
* install.packages("ggplot2") #ggplot2 패키지 설치
* library(ggplot2) #ggplot2 패키지 로딩
* x <- c("a", "a", "b", "c") #문자로 구성된 변수 생성
* qplot(x) #빈도막대그래프 출력
* *기본제공 데이터셋 mpg 활용, 빈도막대그래프 출력 p.75,
* qplot(data=mpg, x=hwy) #x축 hwy, y축은 그 빈도
* qplot(data=mpg, x=cty) #x축 cty, y축은 그 빈도
* qplot(data=mpg, x=drv, y=hwy) #x축 dry, y축 hwy
* qplot(data=mpg, x=drv, y=hwy, geom="line") #x축 dry, y축 hwy, 선 그래프
* qplot(data=mpg, x=drv, y=hwy, geom="boxplot") #x축 dry, y축 hwy, 상자 그래프
* qplot(data=mpg, x=drv, y=hwy, geom="boxplot", colour=drv) #x축 dry, y축 hwy, 상자 그래프, drv별 색 표현

# 예제(p.77)
* score <- c(80, 60, 70, 50, 90)
* score
* mean(score)
* mean_score <- mean(score)
* mean_score

# 22.9.19 Do it! R - Data Analysis

1) 엑셀 파일 삽입 : 프로젝트 폴더에 xls 파일 복사
 ; esay_r 프로젝트 폴더
2) readxl 패키지 설치하고 로드
 ; install.packages("readxl")
 ; library(readxl)
3) 자료 불러오기
 가-1)엑셀 머리글행이 있는 경우
 ; df_exam <- read_excel("excel_exam.xlsx") # 엑셀 파일을 불러와 df_exam에 할당 ; 폴더에 같이 있을 때
 ; df_exam <- read_excel("C:/easy_r/excel_exam.xlsx") ; 특정 폴더 지정
 가-2)머리글행이 있는 경우
 ; df_exam_novar <- read_excel("excel_exam_novar.xlsx",col_names = F) # 머리글행 없는 경우, col_names = F 로 없음 표시
 가-3)여러 시트인 경우
 ; df_exam_sheet <- read_excel("excel_exam_sheet.xlsx", sheet=3) # 여러 시트인 경우 세번째 시트 호출

 나)csv 파일 불러오기
 ; df_csv_exam <- read.csv("csv_exam.csv") 
 ; df_csv_exam <- read.csv("csv_exam.csv", stringsAsFactors = F) # 문자가 들어있는 파일 불러올 때는 stringsAsFactors
 다)rds 형식 파일 불러오기
 ; df_midterm <- readRDS("df_midterm.rds") #rds형식 data frame 불러오기
 라)rda 형식 파일 불러오기
 ; load("df_midterm.rda")
 마)패키지에 내장된 데이터 불러오기
 ; mpg <- as.data.frame(ggplot2::mpg) #ggplot2의 mpg 데이터를 df 형태로 불러오기 ; install.packages("ggplot2") 선행 필요

 4) 자료 저장하기
 ; write.csv(df_midterm, file="df_midterm.csv") #csv로 저장하기
 ; saveRDS(df_midterm, file="df_midterm.rds") #rds로 저장하기
 ; save(df_midterm, file="df_midterm.rda") #rda로 저장하기

 5) data frame 삭제하기 rm
 ; rm(df_midterm) # rm -> data frame 삭제