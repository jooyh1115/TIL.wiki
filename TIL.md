# Welcome to the TIL wiki!

# 22.9.16 Do it! R - Data Analysis

# 03-1 변하는 수, '변수'이해하기

# 여러 값으로 구성된 변수 만들기( c, seq, by )
## var1 <- c(1, 2, 5, 7, 8) #숫자 5개로 구성된 var1 변수 생성 -> c()
## var2 <- c(1:5) # 1~5까지 연속된 값으로 var2 변수 생성 -> 결과 int [1:5] 1 2 3 4 5
## var3 <- seq(1,5) # 1~5까지 연속 값으로 var3 생성 -> seq() 결과 int [1:5] 1 2 3 4 5
## var4 <- seq(1,10,by=2) # 1~10까지, 2간격 연속 값으로 var4 생성 -> 결과 num [1:5] 1 3 5 7 9
## var5 <- seq(1,10,by=3) # 1~10까지, 3간격 연속 값으로 var5 생성 -> 결과 num [1:4] 1 4 7 10
## var5 <- seq(1,11,by=3) # 1~11까지, 3간격 연속 값으로 var5 생성 -> 결과 num [1:4] 1 4 7 10
## var5 <- seq(1,11,by=3) # 1~13까지, 3간격 연속 값으로 var5 생성 -> 결과 num [1:5] 1 4 7 10 13

## 변수 연산 ( 변수에 숫자 일괄 계산, 변수+변수 계산 가능 )
## var1 + 1 ; var1 1 2 5 7 8 ->   3  4  7  9 10 로 연산, 단 var1이 변하지는 않음
## var6 = var1 + var2 ; var1 {num 1 2 5 7 8} + var2 {int [1:5] 1 2 3 4 5} -> var6 num [1:5] 2 4 8 11 13

# 문자로 된 변수 만들기(str, " " 처리)
## str1 <- "a" #글자 하나
## str2 <- "text" #여러 글자
## str3 <- "Hello World!" #여러 단어
## str4 <- c("a","b","c") # c() 로 여러 개 데이터 저장 가능 -> chr [1:3] "a" "b" "c"
## str5 <- c("Hello!", "World", "is", "good!") -> chr [1:4] "Hello!" "World" "is" "good!"
## *문자 변수는 연산 불가, 문자처리기능을 갖는 함수 이용해야 한다.

# 03-2 마술 상자 같은 '함수' 이해하기

## 숫자를 다루는 함수 이용하기
## x <- c(1,2,3) 숫자형 변수 생성 
## mean(x), max(x), min(x) #함수적용 (평균, 최대값, 최소값)

## 문자를 다루는 함수 이용하기
## str5 # 위에서 만든 str5 chr [1:4] "Hello!" "World" "is" "good!"
## paste(str5, collapse=",")

### paste Help
### Description
### Concatenate vectors after converting to character.

### Usage
### paste (..., sep = " ", collapse = NULL, recycle0 = FALSE)
### paste0(...,            collapse = NULL, recycle0 = FALSE)
### Arguments
### ...	
### one or more R objects, to be converted to character vectors.

### sep	
### a character string to separate the terms. Not NA_character_.

### collapse	
### an optional character string to separate the results. Not NA_character_.

### recycle0	
### logical indicating if zero-length character arguments should lead to the zero-length character(0) after the sep-phase (which turns into "" in the collapse-phase, i.e., when collapse is not NULL).
