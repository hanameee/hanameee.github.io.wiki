## 1. 완주하지 못한 선수

`내 풀이`

```java
import java.util.Arrays;
class Solution {
    public String solution(String[] participant, String[] completion) {
		
    Arrays.sort(participant);
		Arrays.sort(completion);

		for(int i=0 ; i<completion.length; i++) {
			if(participant[i].compareTo(completion[i]) != 0) {
				return participant[i];
			}
		} 
		return participant[(participant.length)-1];
	}
}

//새로 푼 풀이
import java.util.Arrays;

class Solution {
    public static String solution(String[] participant, String[] completion) {    
    Arrays.sort(participant);
    Arrays.sort(completion);
    for(int i=0; i<completion.length; i++) {
        if(!participant[i].equals(completion[i])) {
            return participant[i];
        }
    }	    	
    return participant[(participant.length)-1];
        
    }
}
```

### 0) First Thoughts

particiapant 와 completion을 정렬하고, 인덱스를 비교해서 다른 값이 나오면 걔가 완주하지 못한 애임. 걔를 리턴하면 되겠군.

### 1) 새롭게 찾아본 부분

String[ ] 어떻게 정렬? : Arrays.sort

**[Arrays.sort 사용법]**

```java
import java.util.Arrays; //import 해주고
Arrays.sort(배열 이름); //이렇게 사용한다
```

String[ ] 어떻게 비교? : `==` 아니구요, equals 나 compareTo 를 사용해야 합니다!

**[ == 랑 equals 랑  compareTo 의 차이점 ]**

```java
a==b; //항등 연산자, boolean 반환, 두 객체가 같은 메모리 공간을 가리키는지 체크
a.equals(b); //객체 비교 메서드, boolean 반환, 두 객체의 값이 같은지 체크 (문자열의 데이터/내용을 기반으로 비교)
a.compareTo(b); //integer 반환, 반환값은 아래와 같다

/* 현재 객체 < 인자로 넘어온 객체: return 음수
현재 객체 == 인자로 넘어온 객체: return 0
현재 객체 > 인자로 넘어온 객체: return 양수 */
```

### 2) 실수한 부분

처음에 아래와 같이 풀다가 indexoutofbound(?) 에러 발생함

```java
for(int i=0 ; i<participant.length; i++) {
//i의 범위를 participant의 길이로 잡으면 - completion의 length가 더 작기 때문에, 완주하지 못한 선수가 정렬 후 가장 participant 배열의 가장 마지막 인덱스에 위치할 경우 즉, i=(participant.length)-1 인 경우, completion[i]는 없는 인덱스를 가르키게 된다!
	if(participant[i].compareTo(completion[i]) !=0) {
		System.out.println(participant[i]);
		return participant[i];
	}
}
return " ";
```

그리고 아! for문을 두개 돌려야겠다(?) 하는 신박한 착각이 들어서

```java
for(int i=0 ; i<participant.length; i++) {
	for(int j=0; j<participant.length; j++) {
		if (participant[i].compareTo(participant[j]) != 0) {
			return participant[i];
		}
	} return " ";
}
```

이렇게 풀다가, 노트에 로직을 그려보고 내가 삽질을 하고 있음을 깨달았다. 애초에 동일선상의 인덱스만 비교하면 되서 for문을 2개 돌릴 필요가 없거늘….

### 3) 개선해야 할 부분

`해시` 문제인데, solution 함수가 String[ ] 배열을 매개변수로 받는 걸 보고 신나서 Array를 사용해서 풀어버렸다.

### 4) 잘한 부분

원하는 값이 안나왔을 때, 이클립스에서 직접 main 메서드를 구현해보고 test case를 바꿔가며 돌려본 것 : 잘못 생각한 부분을 찾아내는 것에 도움이 되었다!

### 5) Further Steps

- 이클립스의 debugging 기능을 사용할 줄 알면 잘못 생각하고 있는 부분을 조금 더 빨리 찾을 수 있을 것 같다.
- 노트에 그려가며 풀자
- 해시 사용해서 다시 풀자

---

`다시 푼 풀이`

빼서 갯수 남는 놈아가 무조건 완주 못한 사람!
즉, Key:사람 이름 , Value:갯수로 해서 Participants 배열을 바탕으로 HashMap을 짜고, Completion 배열을 바탕으로 갯수를 빼줬을 때 Value가 하나 남는 Key 값이 무조건 완주 못한 사람!

```java
import java.util.HashMap;

class Solution {
    public String solution(String[] participant, String[] completion) {
    HashMap<String,Integer> hm = new HashMap<>();
	String answer = " ";
    
    for(String part : participant) {
        if(hm.get(part)==null) {
            hm.put(part, 1);
		} else {
			int val = hm.get(part)+1;
			hm.put(part, val); //2가 아닌 이유는, 중복된 값이 2개 이상 있을수도 있으니깐!
			}
		}
		
	for(String part : completion) {
		int val = hm.get(part)-1; //지금 있는 value 값에서 하나 뺀 값을 대입
		hm.put(part,val);	
	    }
		
	for(String key : hm.keySet()) {
		if(hm.get(key) == 1) {
			answer = key;
		    }
	    }
		
    return answer;
    }
}
```

### 1) 새롭게 찾아본 부분

그냥 전반적인 HashMap 공부 (링크: http://tech.javacafe.io/2018/12/03/HashMap/)

특히, 동명이인을 구분하기 위해서 사용한 **getOrDefault** 메소드

getOrDefault(Object key, V defaultValue) : 찾는 key 가 맵에 존재한다면 찾는 key 의 value 를 반환, 없다면 value를 defulatValue 반환

```java
import java.util.HashMap;

class Solution {
    public String solution(String[] participant, String[] completion) {
        String answer = "";
        HashMap<String, Integer> hm = new HashMap<>();
        for (String player : participant) hm.put(player, hm.getOrDefault(player, 0) + 1);
      //맵에 존재하지 않는 (=처음 put되는) player의 경우 value값이 0+1 = 1로 put 될것이고, 중복되는 player의 경우 value 값이 get(player)+1 로 put 될 것임! 즉, 이미 1개 존재한다면 1+1로 2가 될것이고, 2개 존재한다면 2+1로 3이 되겠지. 우와 짱이다...
      
        for (String player : completion) hm.put(player, hm.get(player) - 1); //completion의 player에 대해 value값을 한개씩 빼준다

        for (String key : hm.keySet()) {
            if (hm.get(key) != 0){
              //keySet들 중, key값이 1인 애가 완주 못한 애 (다 빼고 1개 남은)
                answer = key;
            }
        }
        return answer;
    }
}
```



## 2. 모의고사

`내 풀이`

```java

class Solution {
    public int[] solution(int[] answers) {

        int[] std1 = {1,2,3,4,5};
        int[] std2 = {2,1,2,3,2,4,2,5};
        int[] std3 = {3,3,1,1,2,2,4,4,5,5};

        int std1Num = 0;
        int std2Num = 0;
        int std3Num = 0;

        for(int i=0; i<answers.length; i++) {
            int j = i%5;
            if(answers[i] == std1[j]) {
                std1Num++;
            }
        }

        for(int i=0; i<answers.length; i++) {
            int j = i%8;
            if(answers[i] == std2[j]) {
                std2Num++;
            }
        }

        for(int i=0; i<answers.length; i++) {
            int j = i%10;
            if(answers[i] == std3[j]) {
                std3Num++;
            }
        }

        int max = std1Num;
        int cnt=0;
        int[] findMax = {std1Num,std2Num,std3Num};

        for (int i=0; i<3; i++) {
            if(max <= findMax[i]) {
                max = findMax[i];
            }
        }

        for (int i=0; i<3; i++) {
            if(max == findMax[i]) {
                cnt++;
            }
        }

        int[] answer = new int[cnt];

        int cnt2 = 0;        
        for(int i=0; i<3; i++) {
            if(findMax[i]==max) {
                cnt2++;
                answer[cnt2-1]=i+1;
            }
        }

        return answer;
    }
}
```

### 0) First Thoughts

패턴이 반복되니깐, `%` 연산자를 이용해서 각 수포자들의 찍은거 맞춘 갯수를 구하자!
그렇게 수포자들의 정답수는 찾았는데, 이걸 어떻게 프린트 할 것인가…? = 여기서부터 멘붕이었음

### 1) 새롭게 찾아본 부분

- 정수 배열 정렬하기 - 완주하지 못한 선수와 유사하게 Arrays.sort(arr) 이용

### 2) 실수한 부분

- ans1, ans2, ans3 을 넣는게 아니라 1,2,3을 넣었어야 했는데 헷갈렸다. 문제에서 요구하는게 뭔지 똑바로 파악할 것
- answers 인풋에 따라 array의 길이가 가변적인데, 이걸 정수 배열로 구현하려고 했으니 머리가 아프지. ArrayList 를 사용하고, 마지막에 

### 3) 개선해야 할 부분

array는 처음에 배열 size를 정해줘야 하고, add나 remove가 불가능.
그래서 배열 사이즈를 ArrayList를 활용했으면 조금 더 쉬웠을텐데

### 4) 잘한 부분

`%` 연산자 이용한 것. 향상된 for문 사용한 것.

### 5) Further Steps

- ArrayList 사용해서 다시 풀어볼 것

- ArrayList 를 array로 바꾸기 (output이 array 형태로 나와야 하므로)

- 최댓값 구할 때 **Math.max** 기능 - Math 클래스 메서드 조금 더 찾아보기

`다시 푼거`

```java
		ArrayList<Integer> answerList = new ArrayList<>();
		
    	int[] std1 = {1,2,3,4,5};
        int[] std2 = {2,1,2,3,2,4,2,5};
        int[] std3 = {3,3,1,1,2,2,4,4,5,5};
        
        int[] score = {0,0,0};
        
        for(int i=0; i<answers.length; i++) {
        	if(answers[i]==std1[i%5]) {score[0]++;}
        	if(answers[i]==std2[i%8]) {score[1]++;}
        	if(answers[i]==std3[i%10]) {score[2]++;}
        }
        
        int max = Math.max(score[0], Math.max(score[1], score[2]));
        
        for(int i=0; i<score.length; i++) {
        	if(score[i]==max) {
        		answerList.add(i+1);
        	}
        }
        
        Integer[] answerInt = answerList.toArray(new Integer[answerList.size()]);
        int answer[] = Arrays.stream(answerInt).mapToInt(Integer::intValue).toArray();
        return answer;  
```



## 3. 체육복

`내 풀이`

```java
import java.util.ArrayList;
import java.util.Arrays;

class Solution {
    public int solution(int n, int[] lost, int[] reserve) {

        int[] clothes = new int[n];
        Arrays.fill(clothes, 1);
        //체육복 갯수 1로 초기화

        for(int i : lost) {
            clothes[i-1]--;
        }
        //잃어버린 학생들은 하나 더 줄인다

        for(int i : reserve) {
            clothes[i-1]++;
        }
        //여유 있는 애들은 하나 더 늘린다 

        int answer = 0;

        for(int i=0; i<clothes.length; i++) {
            if(clothes[i] == 0) {
                if(i!=(clothes.length-1) && clothes[i+1]==2) {
                    clothes[i+1]=1;
                    answer++;
                } else if(i!=0 && clothes[i-1]==2) {
                    clothes[i-1]=1;
                    answer++;
                }
            }
            else {
                answer++;
            }
        }
        return answer;
    }
}
```

### 0) First Thoughts

그냥…이를 어쩌나…이걸 어떻게 손대야 하나…그랬음
풀이 보고 한참 생각 한 후에야 풀 수 있었다. 모든 학생들의 **체육복 수를 하나의 배열로 놓는다는 생각**을 못하니까 계속 이걸 어쩌나…싶었다

일단 `최댓값` 이라는 부분에서 굉장히 헷갈렸는데 헷갈릴 필요가 없었던 것 같다. 어쩌피 체육복 0인 애들을 기준으로 앞에서부터 탐색하기때문에, 앞에서부터 차곡차곡 채워나가는거니까!

ArrayList까지 안가도, Array 만으로 풀 수 있던 문제였음.

### 1) 새롭게 찾아본 부분

Arrays.fill(배열이름,int) : 모든 배열에 특정 값을 넣어서 초기화!

### 2) 실수한 부분

문제를 시뮬레이션 할 때, 머릿속으로 이런 경우엔 어쩌지? 하지 말고 내가 컴퓨터가 되었다구 생각하고 i=0 부터 차근차근히 시뮬레이션 해 볼것!

### 3) 개선해야 할 부분

n과, lost와, reserve가 각각 다르게 주어졌는데 (다른 size의 배열로) - 이걸 cloth라는 하나의 n크기의 array로 정보를 취합하는걸 생각해내지 못한 것 같다!

### 4) 잘한 부분

없다. 너무 오래 걸렸어.

### 5) Further Steps

- break 랑 continue 용법 알아보기 (참고링크: https://josephian.tistory.com/218)

`break` : 자신이 포함된 하나의 반복문 (while, for문) 혹은 switch 문을 빠져나온다. 주로 if 문과 함께 사용해서 특정 조건을 만족하면 반복문을 빠져나오게 한다.

2개 이상의 loop문을 빠져나가게 하고 싶으면 라벨을 붙인다.

```java
outerLoop: //라벨 붙이기
for() {
  for() {
    if()
      break outerLoop; //한꺼번에 2개 빠져나간다!
  }
}
```

`continue`: if 문과 함께 쓰이며, 자신이 포함된 반복문의 끝으로 이동한다 (continue 문 이후의 코드는 실행되지 않는다)

```java
while(i<=10) {
  if(i%2=0) //i가 짝수면 continue에 의해 다음 반복문 순서로 바로 넘어간다.
    continue;
  println(i); //홀수 값만 출력된다
}
```



## 4. K번째 수

`내 풀이`

```java
import java.util.Arrays;

class Solution {
    public int[] solution(int[] array, int[][] commands) {
        int[] answer = new int[commands.length];

        for(int a=0; a<commands.length; a++) {

            int i = commands[a][0];
            int j = commands[a][1];
            int k = commands[a][2];

            int[] ans = new int[j-i+1];

            int cnt = 0;
            for(int b=(i-1); b<j; b++) {
                ans[cnt] = array[b];
                cnt++;
            }

            Arrays.sort(ans);
            answer[a]= ans[k-1];
        }

        return answer;
    }
}
```

### 0) First Thoughts

이차배열.length 를 활용해서 for문을 돌리면 되겠군! command의 숫자들을 가지고 새롭게 배열을 만들고, sort 한 후 index로 가져오면 되겠군!

### 1) 새롭게 찾아본 부분

Arrays 메서드에 copyOfRange 메서드

```java
for(int i=0; i<commands.length; i++){
  int[] temp = Arrays.copyOfRange(array, commands[i][0]-1, commands[i][1]);
  Arrays.sort(temp);
  answer[i] = temp[commands[i][2]-1];
}
```

Arrays.copyOfRange(배열이름, 시작 index, 끝 index)

### 2) 실수한 부분

for 문 안에서 cnt를 count 할거면, cnt 변수를 for문 밖에서 초기화해줘야 하는데 이걸 자꾸 실수하는 것 같다! **test case로 직접 코드를 따라가보면서 보니 실수를 파악**할 수 있었다. 실제로 문제 풀때는 꼭 코드 따라가볼 것.

### 3) 개선해야 할 부분

의미 없는 변수를 줄이도록 해야겠다. 가독성이 좋지 않음!

### 4) 잘한 부분

그나마 빨리 풀었다.

### 5) Further Steps

- 정렬 할 때 나는 Arrays.sort 썼음! 직접 정렬 해서 풀어보기 (퀵 정렬?)

```java
    public int[] solution(int[] array, int[][] commands) {
        int n = 0;
        int[] ret = new int[commands.length];

        while(n < commands.length){
            int m = commands[n][1] - commands[n][0] + 1;

            if(m == 1){
                ret[n] = array[commands[n++][0]-1];
                continue;
            }

            int[] a = new int[m];
            int j = 0;
            for(int i = commands[n][0]-1; i < commands[n][1]; i++)
                a[j++] = array[i];

            sort(a, 0, m-1);

            ret[n] = a[commands[n++][2]-1];
        }

        return ret;
    }

    void sort(int[] a, int left, int right){
        int pl = left;
        int pr = right;
        int x = a[(pl+pr)/2];

        do{
            while(a[pl] < x) pl++;
            while(a[pr] > x) pr--;
            if(pl <= pr){
                int temp = a[pl];
                a[pl] = a[pr];
                a[pr] = temp;
                pl++;
                pr--;
            }
        }while(pl <= pr);

        if(left < pr) sort(a, left, pr);
        if(right > pl) sort(a, pl, right);
    }
```

- 이클립스…디…디버깅 하는법…차자보자..

  

## 5. 2016년

`내 풀이`

```java
class Solution {
  public String solution(int a, int b) {
    String[] days = {"SUN","MON","TUE","WED","THU","FRI","SAT"};
    int[] mth = {31,29,31,30,31,30,31,31,30,31,30,31};
    int day = 4;
      
    if(a!=1) {
    	for(int i=0; i<a-1; i++) {
        	day += mth[i];   		
    	}
    }
      
    day = day+b;
    String answer = days[day%7];

    return answer;
  }
}
```

### 0) First Thoughts

음…어케하지…분명 자바 책에서 봤는데…
그냥 월별 날짜를 array에 넣고 days로 싹다 더하고 나눗셈 연산자 활용하자!

### 1) 새롭게 찾아본 부분

달력 깎는 노인에게서 본…. **switch문**…다시 한번 복습하자!

```java
switch(a) {
case 1:
  if(b % 7 == 1)
    answer = "FRI";
  else if(b % 7 == 2)
  else
    answer = "THU";
  break;
case 2:
  if(b % 7 == 1)
    answer = "FRI";
  else if(b % 7 == 2)
  else
    answer = "THU";
  break;    
```

### 2) 실수한 부분

`+=` 랑 `=+` 헷갈려서 계속 실수 발생!
결과적으로 **=+ 이런건 없다… a =+ 10 은 a 는 양수 10이다**….이런 말….하핫
조심합시다! (머쓱)

### 3) 개선해야 할 부분



### 4) 잘한 부분

잘 푼것 같당. 비교적 빨리 결심했음! 다른 사람들도 이렇게 비슷하게 풀었네 히히
단, 나는 SUN 부터 시작해서 day에 +4를 해줬어야 했는데, **꼭 문제에 적힌 순서대로 배열을 만들 필요는 없었다** (FRI 부터 시작했어도 되는 것)

### 5) Further Steps

- Java.util에 Calendar 클래스 용법 찾아볼 것



## 6. 가운데 글자 가져오기

### 0) First Thoughts

```java
class Solution {
  public String solution(String s) {
    String answer = "";
    int len = s.length();

    if (len % 2 == 1) {
        answer = s.substring((int)(len/2), (int)(len/2) + 1);
    } else {
        answer = s.substring((int)(len/2)-1, (int)(len/2) + 1);
    }

    System.out.println(answer);
    return answer;
  }
}
```

### 1) 새롭게 찾아본 부분
String 다루는 법 - 항상 미뤄왔던 문자열 파싱 같이 공부하자!

`substring` : 특정 문자열 가져오기

```java
String str = "goodmorning-kil-dong"

String s1 = str.substring(12) ;
// 결과값 kil-dong
// 시작값만 주어지면 그 위치부터 끝까지 추출. 매개변수가 starting index인것

String s2 = str.substring(12,15); 
// 결과값 kil
// 시작값위치부터 끝값-1 위치까지 추출 (끝값위치의 문자는 포함하지않음에 주의!)
```

`charAt`

```java
"goodmorning-kil-dong".charAt(12)
// 결과값 k
  // 12번째 문자 1개만 반환
```

`indexOf` : 

```java
String str2 = "banana";

int a1 = str2.indexOf('a');
// 결과값 1
// 매개변수가 가장 처음 나타나는 위치를 찾음

String str3 = "총 비용은 $45.76";
int a2 = str3.indexOf("$45.76"); 
// 결과값 6
// 문자열이 시작하는 위치를 찾음
```

substring과 indexOf를 잘 활용하면 문자열에서 원하는 애를 가져올 수 있다!

`split`: 특정 문자 기준으로 string 잘라서 배열에 넣어주기

```java
String str = "A,B,C,D";
String[] array = str.split(",");
		    
//출력				
for(int i=0;i<array.length;i++) {
System.out.println(array[i]);
}
		  
//결과값 
//array[0] = A
//array[1] = B
//array[2] = C
//array[3] = D
```

`concat`

`parseInt`

### 2) 실수한 부분

substring은 starting index 부터 시작해서, ending index 전까지! 즉, ending index에 해당하는 char은 가져오지 않는다는 점!

이건 substring의 문법을 잘 몰라서 실수한 것. 그래도 다행히 test case로 해봐서 오답을 보는 슬픈 일은 없었다…. :)

### 3) 개선해야 할 부분

정수끼리의 나눗셈이 "버림" 이라는 점을 감안하면, 궂이 짝/홀수로 나눌 필요가 없었네! 

```java
String getMiddle(String word){
  return word.substring((word.length()-1) / 2, word.length()/2 + 1);    
}
```

짝수의 중간 인덱스는 (n/2)-1과 n/2
홀수의 중간 인덱스는 (n-1)/2 이다
홀수라면 length 하고 /2 했을때 버림이 되어 사실상 n/2가 아니라 (n/2)-1이 된다는 점을 생각하면! 이런 식으로도 간단히 짤 수 있다는 점 참고하자.

### 4) 잘한 부분



### 5) Further Steps

- 입력 - bufferedReader, parseInt, 등등 입력값 원하는대로 받고 추출하는 법

- string 붙이기(concat, +, append) https://rullurangrang.tistory.com/5 https://coding-factory.tistory.com/127

- parseInt https://ee6160.tistory.com/62

  

## 7. 같은 숫자는 싫어

`내 풀이`

```java
ArrayList<Integer> array = new ArrayList();
		
for(int i=0; i<arr.length-1; i++) {
  if(arr[i] != arr[i+1]) {
    array.add(arr[i]);
  }
}

array.add(arr[arr.length-1]); //마지막꺼는 무조건 들어가야하는거였다!


int cnt = 0;
int[] answer = new int [array.size()];
for(int i : array) {
  answer[cnt] = i;
  cnt++;
}

return answer;
```

### 0) First Thoughts

중복 노노니까, Hash 어쩌고로 keySet? 그거 찾고, value로 정렬해서 두둥 하면 되지 않을까? 뭐 그런 생각. Array로 풀 수도 있을 것 같지만 그냥… > 그냥 Array로 푸는 문제였다 하핫! keySet으로 정렬하는 것 같은건 없고여…애초에 쌍으로 된 애들이 아니라서 Array로 풀면 된당

### 1) 새롭게 찾아본 부분

ArrayList 를 list로 바꿀 때

```Java
import java.util.*;

public class Solution {
    public int[] solution(int []arr) {
        LinkedList<Integer> list = new LinkedList<Integer>();
        list.add(arr[0]);
        for(int i=1; i<arr.length;i++){
            if(arr[i]!=list.getLast()){
                list.add(arr[i]);
            }

        }
        Integer[] listing = list.toArray(new Integer[list.size()]);
      //STEP1 LIST를 ARRAY로 (Integer 타입) list.size()에 해당하는 new Integer을 toArray의 파라미터로 넣어주고, 이를 새로운 Integer 정수 배열에 할당한다!
      
        int []answer =Arrays.stream(listing).mapToInt(Integer::intValue).toArray();
      //Integer 타입 ARRAY를 INT 타입 ARRAY로! Arrays.stream을 만들어서 stream의 파라미터로 대상이 되는 integer 타입 배열을 넣어주고, mapToInt 메서드를 통해 integer을 intValue로, 그리고 마지막에 stream을 toArray로!!
        return answer;
    }
}
```

이거 몇번 연습해볼것 - 근데 시간이 너무 많이 훨배 오래걸리는데…? 띠용...

### 2) 실수한 부분

-

### 3) 개선해야 할 부분

효율성 똥망…27인가 나왔다…속도 개선을 생각해보자! 왜 느렸는지.
근데..다른 사람들 것도 비슷하넹 앗…모지...

### 4) 잘한 부분

-

### 5) Further Steps

-



## 8. 나누어 떨어지는 숫자 배열

`내 풀이`

```java
ArrayList<Integer> ansList = new ArrayList<>();
for(int i : arr) {
    if(i%divisor==0) {
        ansList.add(i);
    }
}

if(ansList.size()==0) {
    ansList.add(-1);
}
//요거 까먹을 뻔 했다! 예외 잘 보자아

int cnt = 0;
int[] answer = new int[ansList.size()];
for(int i : ansList) {
    answer[cnt] = i;
    cnt++;
}


Arrays.sort(answer);

for(int a : answer) {
    System.out.print(a+" ");
}

return answer;
```



### 0) First Thoughts

정렬을 Arrays.sort 사용하지 말고 그냥 해볼까? 일단 풀고, 4번 K번째수랑 같이 다시 해보자!

### 1) 새롭게 찾아본 부분

람다의 위대함을 볼 수 있어따. 한줄컷 오졌구여...

```java
return Arrays.stream(array).filter(factor -> factor % divisor == 0).toArray();
//근데 이건 개편되기 전인듯? 정렬도 안되어있고 (정렬 어케할지 생각해보자) -1 하는것도 반영 안되어있음.
```

정렬 무조건 책보고 다시 공부!!! 중요중요!!!

### 2) 실수한 부분

divisor로 나눠떨어지는 애 없으면 -1 넣으라는거 깜빡했다가 틀렸다 힝구

### 3) 개선해야 할 부분

-

### 4) 잘한 부분

-

### 5) Further Steps

- 책보고 정렬공부하기

  

## 9. 두 정수 사이의 합

### 0) First Thoughts

쉽다!

### 1) 새롭게 찾아본 부분

Swap 이거 왜안되는거냐 : https://gurchin.tistory.com/29 이 링크 참고해보기!!

### 2) 실수한 부분

값 초기화 잊지 말자!

앗….a와 b의 대소관계가 정해져 있지 않았네…하핫…**문제의 조건을 잘 읽자** 제발…! 나는 Swap 하는 방식으로 했는데 사람들은 Math.max랑 Math.min을 썼다. 참고!

또 삼항연산자 사용해서 이렇게 하기도

```java
for (int i = ((a < b) ? a : b); i <= ((a < b) ? b : a); i++) 
```

깔끔하다!

### 3) 개선해야 할 부분



### 4) 잘한 부분



### 5) Further Steps



## 10. 문자열 내 마음대로 정렬하기

```java
class Solution {
  public String[] solution(String[] strings, int n) {
      
		  String[] charArr = new String[strings.length];
		  
		 
		  for(int i=0; i<strings.length; i++) {
			 charArr[i] = strings[i].substring(n, n+1);
		  }
		  
		  for(int i=0; i<charArr.length-1; i++) {
			  for(int j=charArr.length-1; j>i; j--) {
				  if(charArr[j-1].compareTo(charArr[j])>0){
					  String temp = charArr[j-1];
					  charArr[j-1] = charArr[j];
					  charArr[j] = temp;
					  
						
					  String temp2 =strings[j-1];
					  strings[j-1] = strings[j];
					  strings[j] = temp2;

				  } else if(charArr[j-1].compareTo(charArr[j])==0) {
					  if(strings[j-1].compareTo(strings[j])>0) {
						  String temp = strings[j-1];
						  strings[j-1] = strings[j];
						  strings[j] = temp;
					  }
				  }	
			  }
		  }
	      return strings;
  }
}
```

### 0) First Thoughts



### 1) 새롭게 찾아본 부분

Comparator, Comparable 에 대해서! (오버라이드 해서 SORT)

```java
import java.util.*;

class Solution {
  public String[] solution(String[] strings, int n) {
      Arrays.sort(strings, new Comparator<String>(){
          @Override
          public int compare(String s1, String s2){
              if(s1.charAt(n) > s2.charAt(n)) return 1;
              else if(s1.charAt(n) == s2.charAt(n)) return s1.compareTo(s2);
              else if(s1.charAt(n) < s2.charAt(n)) return -1;
              else return 0;
          }
      });
      return strings;
  }
}
```

얜 뭘까

```java
import java.util.*;

class Solution {
    public String[] solution(String[] strings, int n) {
        String[] answer = {};
        ArrayList<String> arr = new ArrayList<>();
        for (int i = 0; i < strings.length; i++) {
            arr.add("" + strings[i].charAt(n) + strings[i]);
        }
        Collections.sort(arr);
        answer = new String[arr.size()];
        for (int i = 0; i < arr.size(); i++) {
            answer[i] = arr.get(i).substring(1, arr.get(i).length());
        }
        return answer;
    }
}
//개쩐다...Collection.sort를 이용하려고 ArrayList를 만들어서 가장 앞에 n번째 char을 붙여주고, 그리고 나서 sort 한 뒤 substring을 이용해 answer 
```



### 2) 실수한 부분

진짜 개 헤맸다…하….

### 3) 개선해야 할 부분



### 4) 잘한 부분



### 5) Further Steps



## 11. 수박수박수박수

### 0) First Thoughts

```java
class Solution {
  public String solution(int n) {
      // String[] answer = new String[n]; 궂이 배열 만들 필요 없더라.
      StringBuilder sb = new StringBuilder();
      String ans = "";
      for(int i=0; i<n; i++){
          if(i%2==0) {
              sb.append("수");
              } else{
              sb.append("박");
              }
      }
      
      ans = sb.toString();
      return ans;
  }
}
```



### 1) 새롭게 찾아본 부분

array를 string으로 바꾸는 법 

- StringBuilder 만들고 .append 사용

근데 사실 array까지 갈 필요도 없고 그냥 + 연산자 활용하면 되었당…

```Java
//삼항연산자 사용한 깔끔한 풀이!
public String watermelon(int n){
  String result = "";
  for (int i = 0; i < n; i++)
    result += i % 2 == 0 ? "수" : "박";
  return result;
}
```



### 2) 실수한 부분



### 3) 개선해야 할 부분

역시 한줄컷하는 장인들이 있다.

```java
//개쩌는 풀이 
public String watermelon(int n){
return new String(new char [n/2+1]).replace("\0", "수박").substring(0,n);
    }
// n/2+1만큼 (+1인 이유는 1부터 시작하니껜!) null char 배열을 만들고, null을 수박으로 채우고, substring으로..햐 오졌다.
```

### 4) 잘한 부분



### 5) Further Steps

## 12. 문자열 내림차순으로 배치하기 - 요 문제 좀더 공부!

`내 코드`

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;

public class Solution {
	  public static String solution(String s) {
	      String answer = "";
	      ArrayList<String> upperList = new ArrayList<>();
	      ArrayList<String> lowerList = new ArrayList<>();

	      for(int i=0; i<s.length(); i++) {
	    	  char ch = s.charAt(i);
	    	  
	    	  if(Character.isUpperCase(ch)) {
	    		  String st = Character.toString(ch);
	    		  upperList.add(st);
	    	  } else {
	    		  String st = Character.toString(ch);
	    		  lowerList.add(st);
	    	  }
	      }
	      
	      Collections.sort(upperList, new DescendingString());
	      Collections.sort(lowerList, new DescendingString());
	      
	      ArrayList<String> list = new ArrayList<String>(lowerList);
	      list.addAll(upperList);
	      
	      for(String i : list) {
		      answer += i; 	    	  
	      }

	      System.out.println(answer);
	      return answer;
	  }
}

class DescendingString implements Comparator<String> {
	@Override public int compare(String a, String b) {
		return b.compareTo(a);
		}
	}
```

### 0) First Thoughts

대문자들은 따로, 소문자들은 따로 분리해서 각각 내림차순으로 정렬하고, 합치자!

### 1) 새롭게 찾아본 부분

ArrayList 합치기 

ArrayList 오름차순, 내림차순 정렬하기 (내림차순은 comparator override 해서 사용! https://allg.tistory.com/12 )

StringBuilder 좀더 찾아보기

### 2) 실수한 부분



### 3) 개선해야 할 부분

나는 내림차순 위해 comparator을 재정의하는 방법을 썼는데, StringBuilder에 reverse 기능이 있는듯? 모범답안 참고!

### 4) 잘한 부분



### 5) Further Steps



## 13. 서울에서 김서방 찾기

`내 풀이`

```java
class Solution {
  public String solution(String[] seoul) {
      String answer = "";

      int x = 0;

      for(x = 0; x < seoul.length; x++) {
          if(seoul[x].equals("Kim")){
              break;
          }
      }

      answer = "김서방은 " + x + "에 있다";

      return answer;
  }
}
```

### 2) 실수한 부분

equals랑 == 조심하라구 했지!! 바부야



## 14. 소수 찾기

### 0) First Thoughts

뭐야…개어려워…n 이하의 소수 배열을 만들자! 우와! for문 2개! 효율성 테스트 실패!

```java
import java.util.ArrayList;

class Solution {
  public int solution(int n) {  
      ArrayList<Integer> prList = new ArrayList<>();
      int answer = 0;

      prList.add(2);
      prList.add(3);

      if(n>=6) {
      for(int i=5; i<n; i+=2) {
          boolean flag = true;

          for(int pr : prList) {
              if(Math.sqrt(n)>=pr && i%pr==0) {
                  flag = false;
                  break;
              }
          }

          if(flag == true) {
              prList.add(i);
          }
        }
      }

      if(n>=6) {
          answer = prList.size();
      } else if(n==5) {
          answer = 3;
      } else if(n>=3) {
          answer = 2;
      } else if(n==2) {
          answer = 1;
      }

      return answer;  
  }
}
//풀었지만 효율성 테스트를 통과하지 못해따. 하핫! 죽고싶따!

class Solution {
  public int solution(int n) {  
      
      int answer = 0;
      boolean[] isPrime = new boolean[n+1];
      
      for(int i=2; i<=n; i++) {
          isPrime[i] = true;
      }

      for(int i=2; i<=Math.sqrt(n); i++) {
          if(isPrime[i] == false) {
              continue;
          }
          for(int j=i*2; j<=n; j+=i) {
              isPrime[j] = false;
          }
      }

      for(boolean b : isPrime) {
          if(b==true) {
              answer++;
          }
      }
      
      System.out.println(answer);
      return answer; 
  }
}

//에라토스테네스의 체 흑흑흑흐긓긓그
```

### 1) 새롭게 알게 된 부분

꼭 "뺄" 필요는 없다 (arrayList 사용해서)
array에서 0/1으로 체크한 뒤, 특정 값만 프린트 해도 된다. 아. 이거 진짜...

Continue 문 적절히 사용하면 실행 속도를 월등하게 줄일 수 있다! 어떻게 하면 더 잘 풀지를 항상 고민해야겠다.

```java
if(isPrime[i] == false) {
  continue;
}
//continue 문을 사용하면 계산 시간을 훨씬 줄일 수 있다! 아예 체크한 만큼은 for문이 안도니까!!
for(int j=i*2; j<=n; j+=i) {
  isPrime[j] = false;
}
//여기서 j를 2*2, 2*3, 2*4...늘리니까 별도로 j값 제한을 안두고 j<=n 이라고만 해도 되는거지! 아 진짜 배울 점 많다. 하....
```



##15. 문자열을 정수로 바꾸기

`내 풀이`

```java
class Solution {
  public int solution(String s) {
      int ans = Integer.parseInt(s);
      return ans;
  }
}
```

Integer 클래스에서 제공하는 Integer.parseInt 사용했다.
Wrapper 클래스와 그 메서드들 알아두기!

`참고할 풀이`

```java
boolean isPlus = (str.charAt(0)=='-') ? false : true;
int ans=0;
int i = isPlus ? 0 : 1;
for(; i<str.length(); i++){
  ans = 10*ans + str.charAt(i)-'0';
}
//ans 부분 정의하는게 이해가 안된당!

return isPlus ? ans : -1 * ans;
}
```



##16. 시저 암호

요 문제는 아스키코드를 알아야겠군! 아스키 찾아서 풀었당.

`내 풀이 `

```java
class Solution {
  public String solution(String s, int n) {
	      
      StringBuilder sb = new StringBuilder();   
      int[] chArr = new int[s.length()];
	      
      for(int i=0; i<s.length(); i++) { 
          chArr[i] = (int)s.charAt(i);  
         if(chArr[i]==32) {
             continue;
         } else if(chArr[i] <=90 && chArr[i]+n>90) {
             chArr[i]= chArr[i]+n-26;
         } else if (chArr[i] >=97 && chArr[i]+n>122) {
             chArr[i] = chArr[i]+n-26;
         } else {
             chArr[i] = chArr[i]+n;
         }
      }

      for(int i : chArr) {
          sb.append((char)i);
      }

      String answer = sb.toString();
    	//string builder을 string으로!
      return answer;
  }
}
```

난 왜 StringBuilder을 썼나? append를 쓰기 위해서!
StringBuilder의 장점: 문자열을 자유로이 수정할 수 있다!

```java
//생성
StringBuilder sb = new StringBuilder();
//뒤에 문자열 추가
sb.append("추가하고 싶은 문자열");
//중간에 문자열 삽입
sb.insert(int offset, AnyType anything);
//중간에 특정 범위 삭제
sb.delete(int start, int end);
//index로 특정 인덱스 삭제
sb.deleteCharAt(int index) ;
//지정된 영역을 새로운 string으로 변경
sb.replace(int start, int end, String string);
//순서 거꾸로 변환
sb.reverse();
//String으로 변경
sb.toString();
```

등등...https://somingoose.tistory.com/1 링크 참고!

`참고할 풀이`

```java
String caesar(String s, int n) {
  String result = "";
  for (int i = 0; i < s.length(); i++) {
    char ch = s.charAt(i);
    //나는 대소문자를 아스키코드 기준으로 분기를 나눴는데, Character.isLowerCase랑 isUpperCase로 나누니까 깔끔하다!
    if (Character.isLowerCase(ch)) {
      ch = (char) ((ch - 'a' + n) % 26 + 'a');
      //ch에서 'a'를 빼서 a=0~z=25로 일괄적으로 만들어주고, n을 더한뒤 26으로 나눠 뒤로 미뤘을 시 25를 초과하는 (z를 넘는) 애들에 대해선 다시 a로 되돌아가게! 그리고 다시 'a'를 더해서 원래의 위치로 되돌려준다!
    } else if (Character.isUpperCase(ch)) {
      ch = (char) ((ch - 'A' + n) % 26 + 'A');
    }
    result += ch;
  }
  return result;
}
```

```java
public String caesar(String s, int _n) {
  return s.chars().map(c -> {
    int n = _n % 26;
    if (c >= 'a' && c <= 'z') {
      return 'a' + (c - 'a' + n) % 26;
    } else if (c >= 'A' && c <= 'Z') {
      return 'A' + (c - 'A' + n) % 26;
    } else {
      return c;
    }
  }).mapToObj(c -> String.valueOf((char)c))
    .reduce((a, b) -> a + b).orElse("");
}
```

+) 람다식…map…mapToObj 이거 뭔지 찾아보자…힝구



## 17. 약수의 합

`내 풀이`

```java
class Solution {
  public int solution(int n) {
    int answer = 0;
    for(int i=1; i<=Math.sqrt(n); i++) {
        if(n%i==0 && i!=Math.sqrt(n)) {
            answer+=i;
            answer+=(n/i);
        } else if(i==Math.sqrt(n)) {
            answer+=i;
        }
    }
    System.out.println(answer);
    return answer;
  }
}

//다시 푼 풀이
	public static int solution(int n) {
		int ans = 0;
		for(int i=1; i<=Math.sqrt(n); i++) {
			if(n%i==0) {
				if(i!=Math.sqrt(n)) {
					ans += (n/i);
				}
				ans += i;
			}
		}
		System.out.println(ans);
	    return ans;
	}
```

잘한점: 에라토스테네스의 체 활용해서 n 제곱근 전까지만 탐색했다! 
제곱근의 경우 2번 더해지면 안되니까, 분기를 나눴당. 희희



## 18. 이상한 문자 만들기

뭔가 문자 다루는 것에 있어서 자꾸 Character의 메서드와 String의 메서드를 헷갈리는 것 같다! 이부분 확실하게 정리하면 좋을 것 같다.

Char 배열 String으로 변환하기

```java
//엄청 쉽다! new String(char 배열 이름)
char[] arr = {'h', 'e', 'l', 'l', 'o'};
String str = new String(arr);
System.out.println(str);
// 결과값: hello
```

`내 풀이`

```java
//1. 처음에는 대소문자 바꿔주는 함수를 따로 만들었었다
StringBuilder sb = new StringBuilder();
String answer = "";

String[] arr = new String[s.split(" ",-1).length];
//사람들이 댓글에서 -1 하라고 하는데...왜그러는건지 모르겠넹
arr = s.split(" ");

for(int i=0; i<arr.length; i++) {
  arr[i] = strangeWord(arr[i]);
  sb.append(arr[i]+" ");
}
String ans = sb.deleteCharAt(s.length()).toString();
return ans;
}

public static String strangeWord(String s) {
  char[] arr = new char[s.length()];
  for(int i=0; i<s.length(); i++) {
    if(i%2==0) {
      arr[i] = Character.toUpperCase(s.charAt(i));
    } else {
      arr[i] = Character.toLowerCase(s.charAt(i));				
    }
  }
  s = new String(arr);
  return s;

//그런데 자꾸 런타임에러가 나서...힝구...아래처럼 하나로 합치니 괜찮았다!
String answer = "";

String[] arr = new String[s.split(" ").length];
arr = s.split(" ",-1);


for(int a=0; a<arr.length; a++) {
  char[] carr = new char[arr[a].length()];
  for(int i=0; i<arr[a].length(); i++) {
    if(i%2==0) {
      carr[i] = Character.toUpperCase(arr[a].charAt(i));
    } else {
      carr[i] = Character.toLowerCase(arr[a].charAt(i));				
    }
  }
  arr[a] = new String(carr);
}

for(String word : arr) {
  answer+=word+" ";			
}
answer = answer.substring(0, answer.length()-1);
return answer;	
```

StringBuilder 사용하지 않고, + 연산자와 substring 활용해서 풀었다!
특히 마지막 공백 빼줄때 index 설정이 조금 헷갈렸는데,

```java
String str = "goodmorning-kil-dong"

String s2 = str.substring(12,15); 
// 결과값 kil
// 시작값위치(0)부터 끝값-1 위치까지 추출 (끝값위치의 문자는 포함하지않음에 주의!)
```

String도 배열과 똑같이 0부터 시작이고, 마지막 인덱스는 포함하지 않는다는걸 유의하자!



##19. 자릿수 더하기

```java
import java.util.*;

public class Solution {
    public int solution(int n) {
        
    	int cnt = 0;
    	int answer = 0;
    	
    	int testN = n;
    	while(testN>=1) {
    		testN = testN/10;
    		cnt++;
    	}
      //n의 자릿수 구해서 cnt에 저장
    	
    	String ans = n+"";
      //int n을 string으로 바꾸기 쉽다! 그냥 공란을 더해주면 된다.
    	
    	for(int i=0; i<cnt; i++) {
    	answer += Character.getNumericValue(ans.charAt(i));
    	}
      //Character의 또다른 메서드! getNumericValue
    	
    	System.out.println(answer);
        return answer;
    }
}
```

Char을 int로 사용하기 (1.있는 그대로의 정수값 2.아스키코드)

```java
changeNum = Character.getNumericValue(ch); // 1이면 int 1으로 바뀐다
changeNum2 = (int)ch; // 1이면 int 49로 바뀐다 (아스키코드)
```

있는 그대로 쓰려면 Character.getNumericValue를 써야 합니당!

`참고할 코드 `

```java
int answer = 0;

while(true){
  answer+=n%10;
  if(n<10)
    break;

  n=n/10;
}
```

얘 이해해보자

## 20. 짝수와 홀수

`내 코드`

```java
class Solution {
  public String solution(int num) {
      String answer = (num%2==0)?"Even":"Odd";
      return answer;
  }
}
```

습관적으로 If else 쓰려다가 삼항연산자 생각나서!
더 짧게 하려면 return에다 아예 해버렸어도 OK.



## 21. 자연수 뒤집어 배열로 만들기

`내 코드`

```java
class Solution {
  public int[] solution(long n) {
      
		int cnt = 0;
		long testN = n;
      
		while(testN>=1) {
			testN = testN/10;
			cnt++;
		}
      
		String strN = n+"";
		int[] answer = new int[cnt];
      
		for(int i=0; i<cnt; i++) {
			answer[answer.length-1-i] = Character.getNumericValue(strN.charAt(i));
		}

		return answer;
  }
}
```

자릿수를 구하고, getNumericValue를 통해 array에 하나씩 집어넣었다!

`참고할 만한 코드`

```java
class Solution {
  public int[] solution(long n) {
      String a = "" + n;
        int[] answer = new int[a.length()];
        int cnt=0;

        while(n>0) {
            answer[cnt]=(int)(n%10);
            n/=10;
          //처음엔 1의 자릿수, 그리고 n을 10으로 나눠버려서 2의 자릿수...
            System.out.println(n);
            cnt++;
        }
      return answer;
  }
}
```

자릿수 구할 때 궂이 나누는 과정이 없었어도 되는구나!
공백 문자열 더해서 String 화 시키고, String.length() 했으면 된다!

getNumericValue 없이도 n을 계속 10으로 나눈 나머지를 가지고 (10으로 계속 나누면 100의 자릿수든 1000의 자릿수든 계속 1의자릿수 구할 때처럼 n%10으로 구할 수 있으므로!) 구할 수 있는 점 check!

오히려 거꾸로 구하라고 해서 편한 case네



## 22. 정수 내림차순으로 배치하기

string을 long으로 변환하는법? (int는 Integer.parseInt 로 한다지만, Long은 어쩌나...)

```java
String str = "abced";
long val = Long.parseLong(str);

//뭐야...쉽자나... Integer.parseInt 랑 똑같쟈나...행복하쟈나...
```

`내 풀이`

```java
import java.util.Arrays;

class Solution {
  public long solution(long n) {
		
      StringBuilder sb = new StringBuilder();
		
		long answer = 0;
		String ans = n+"";

		int[] arr = new int[ans.length()];
		for(int i=0; i<ans.length(); i++) {
			arr[i] = Character.getNumericValue(ans.charAt(i));
		}
		
		Arrays.sort(arr);
		
		for(int i : arr) {
			sb.append(i+"");
		}
		
		String temp = sb.reverse().toString();
		answer = Long.parseLong(temp);
		
		return answer;
  }
}
```

일단 자릿수를 가져오는거니까 String으로 변환해서 각각의 Char을 Array에 넣고, Char 대신 Int로 변환하기 위해 Character.getNumericValue 사용!

Int 배열을 arr로 일렬배렬하고 (일단 오름차순으로), sb에다가 더해준다. 오잉 근데 생각해보니 궂이 중간에 숫자(n)>문자열(ans)>숫자배열(arr)>문자(sb)>숫자(long) 할 필요 없이 그냥 숫자>문자열>숫자 하면 안되나…? 싶은 생각이 들어서 해봤는데 된다! 더 빠르다 심지어. Character.getNumericValue이런것두 필요 없네!

```java
import java.util.Arrays;

class Solution {
  public long solution(long n) {
		StringBuilder sb = new StringBuilder();
		
		long answer = 0;
		String ans = n+"";
    //n을 문자열 화 시키는 과정을 한번만 진행하고

		char[] arr = new char[ans.length()];
		for(int i=0; i<ans.length(); i++) {
			arr[i] = ans.charAt(i);
		}
    //Arrays.sort 쓰기 위해 char Array에 넣어주고
		
		Arrays.sort(arr);
		//내림차순으로 쓰까주고
    
		for(char i : arr) {
			sb.append(i);
		}
		
		String temp = sb.reverse().toString();
    //sb의 reverse 메소드 활용해서 다시 오름차순으로 해준뒤 toString으로!
		answer = Long.parseLong(temp);
    //마지막으로 새로 배운 parseLong 활용해주면 끝!
    
		return answer;
  }
}
```

`내 코드의 더 깔끔한 버전`

```java
import java.util.*;

class Solution {
  public long solution(long n) {
        String[] list = String.valueOf(n).split("");
        Arrays.sort(list);

        StringBuilder sb = new StringBuilder();
        for (String aList : list) sb.append(aList);

        return Long.parseLong(sb.reverse().toString());
  }
}
```

`람다 활용한 버전`

```java
import java.util.*;

class Solution {
    public long solution(long n) {
        return Long.parseLong(String.valueOf(n).chars().mapToObj(ch -> (char) ch)
                .sorted(Comparator.reverseOrder())
                .collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append)
                .toString());
    }
}
```

아니 뭐가 이렇게 길어ㅋㅋㅋㅋ String에 뭔가 엄청나게 많은 후처리를 하고 결과적으로 그 String을 parseLong을 통해 반환한 것 같은데…

valueOf(n).chars().mapToObj(ch->(char)ch).sorted(Comparator.reverseOrder()).collect(StringBuilder::new,StringBuilder::appendCodePoint,StringBuilder::append).toString()) 음…일단 pass - 람다 다시한번 공부하고 돌아오자!



##23. 정수 제곱근 판별

`내 풀이`

```java
class Solution {
  public long solution(long n) {
      
		long answer = 0;
      
		if(Math.sqrt(n)%1.0==0.0) {
			answer = (long)Math.pow(Math.sqrt(n)+1, 2);
		} else {
			answer = -1;
		}
      
		return answer;
  }
}
```

오늘 배운 Math.pow(밑,지수) 활용했고, 나는 Double로 나눴을때 0.0이면 정수임을 활용!

다른 코드들은 다 비슷하고 [n이 정수 x의 제곱이라면] 을 파악하는 코드에서 차이가 나는 것 같다.

```java
if (Math.pow((int)Math.sqrt(n), 2) == n) {
  //만약 제곱근을 (int)형으로 변환해서 pow한게 n이라면 제곱근이 정수란 뜻이겠지
  return (long) Math.pow(Math.sqrt(n) + 1, 2);
  //그렇다면 정수 제곱근+1 해서 리턴하고 아님 -1 해라 와웅깔끔쓰
}

return -1;
```

```java
long answer = 0;

double sqr = Math.sqrt(n);
if (sqr == Math.ceil(sqr)) {
  //Math.ceil (즉 올림) 한게 sqr이라면 정수란 뜻이겠지! Math.floor (내림)도 마찬가지 로직을 사용할 수 있을 것임.
  answer = (long) Math.pow((Math.ceil(sqr) + 1), 2);
} else {
  answer = -1;
}
return answer;
```



##24. 제일 작은 수 제거하기

`내 풀이`

```java
import java.util.ArrayList;
import java.util.Arrays;

class Solution {
  public int[] solution(int[] arr) {
      
		ArrayList<Integer> intList = new ArrayList<>();
		
		if(arr.length==1) {
			
			int[] answer = {-1};

			return answer;
			
		} else {
			
			for(int i : arr) {
				intList.add(i);
			}
			
			int min = arr[0];
			for(int i=0; i<arr.length-1; i++) {
				if(min>Math.min(arr[i], arr[i+1])) {
					min = Math.min(arr[i], arr[i+1]);
				}
			}
      //요부분에서 실수했다! 처음에 그냥 min = Math.min(arr[i],arr[i+1]) 이케 생각해가지고 실수했다! 그럼 기존 min 값이 -1이었고 마지막에 100,101 나오면 100이 min값으로 초기화 되버리는건데...! 기존 Min값을 밖에서 초기화하고, 새로운 min값을 기존 min값과 비교했어야 했당.

			intList.remove(intList.indexOf(min));
			Integer[] answerArr = intList.toArray(new Integer[intList.size()]);
			
			int[] answer = Arrays.stream(answerArr).mapToInt(Integer::intValue).toArray();

	        return answer;
  
        }
  }
}
```

가장 작은 수를 발라내기 위해 bubble sort를 사용했다. Math.min을 사용했는데 로직을 착각하여…! 

**Q. 람다식과 Stream의 차이가 모야… 좀더 공부하자**

`참고할 풀이들`

```java
import java.util.*;
import java.util.stream.Collectors;

class Solution {
    public int[] solution(int[] arr) {
        List<Integer> list = Arrays.stream(arr).boxed().collect(Collectors.toList());
      //boxed..collect 이건 뭔지 모르겠네...찾아보우자....
        Arrays.sort(arr);
        list.remove(list.indexOf(arr[0]));
        if (list.size() <= 0) return new int[]{-1};
        return list.stream().mapToInt(i->i).toArray();
    }
}
//Stream과 람다식 (그놈의 mapTo어쩌고...)을 활용한 것 같다! 
```

```java
import java.util.Arrays;
import java.util.stream.Stream;
import java.util.List;
import java.util.ArrayList;
  
public int[] solution(int[] arr) {
      if (arr.length <= 1) return new int[]{ -1 };
      int min = Arrays.stream(arr).min().getAsInt();
      return Arrays.stream(arr).filter(i -> i != min).toArray();
  }
```

위의 두 풀이 모두 Stream과 람다식 활용! 꼭 공부를 하긴 해야겠군..

## 25. 최대공약수와 최소공배수

`내 풀이`

```java
import java.util.ArrayList;
import java.util.Collections;

class Solution {
  public int[] solution(int n, int m) {
    int[] answer = new int[2]; //최대공약수, 최소공배수를 넣어 리턴할 배열

    int Snum = Math.min(n, m);
    int Lnum = Math.max(n, m);

    int GCD = 0;
    int LCM = 0;
    //둘이 같으면?

    ArrayList<Integer> divList = new ArrayList<>();

    for(int i=1; i<=Math.sqrt(Snum); i++) {
        if(Snum%i==0 && i!=Math.sqrt(Snum)) {

            divList.add(i);
            divList.add(Snum/i);

        } else if(i==Math.sqrt(Snum)) {
            divList.add(i);
        }
    } //작은 수의 약수 리스트 추가 완료


    Collections.sort(divList); //List를 sort 하는 방법! Collections.sort를 쓴다
    for(int i=divList.size()-1; i>=0; i--) {
        if(Lnum%divList.get(i)==0) {
            GCD = divList.get(i); //최대를 구해야 하니, 정렬해두고 뒷쪽 인덱스부터 순회하면서 나오자마자 break!
            break;
        }
    }

   LCM = (Lnum/GCD)*Snum; //다시 쓰면 Lnum*Snum/GCD 즉 두값의 곱/GCD군!
   answer[0] = GCD;
   answer[1] = LCM;
   return answer;
  }
}
```

나는 뭔가 에라토스테네스스럽게 풀었다ㅋㅋ
유클리드 호제법 (재귀함수) 바탕으로 다시 한번 풀어보기!

`다시 푼 풀이`

```java
class Solution {
	public static int[] solution(int n, int m) {
		
	    int[] answer = new int[2]; //최대공약수, 최소공배수를 넣어 리턴할 배열
	    
	    int Snum = Math.min(n, m);
	    int Lnum = Math.max(n, m);
	    
	    answer[0] = gcd(Lnum,Snum);
	    answer[1] = Lnum*Snum/answer[0];

	   return answer;
	}
	
	public static int gcd(int p, int q) {
        
		// if(q==0) {
		// 	return p;
		// } else {
		// 	return gcd(q,p%q);
		// }
    //둘다 상관 없는 것 같다!
        
		if(p%q==0) {
			return q;
		} else {
			return gcd(q,p%q);
		}
    }
    
}
```



##26. 콜라츠 추측

`내 풀이`

```java
class Solution {
	  public static int solution(long num) {
		  int cnt = 0;
		  return Collatz(num,cnt);
	  } //int 범위 넘을 수 있어서 long으로 파라메터 받아야 한다! 조심
	  
		public static int Collatz(long n, int cnt){
			while(cnt<500) {
				if(n==1) {
					System.out.println(cnt);
					return cnt;
				} else if(n%2==0) {
					cnt++;
					return Collatz(n/2,cnt);
				} else {
					cnt++;
					return Collatz(n*3+1,cnt);
				}
			}
			System.out.println(-1);
			return -1;	
		}
}
```

처음에 int로 했다가 3번째 test case가 자꾸 cnt 488 이 나와서 뭔가…했는데 주어지는 input 값이 int 범위 내에 있어도, 홀수라서 재귀함수에서 *3이 되면 int 범위를 넘을 수 있기 때문에 값이 다르게 계산되는 것 같았다! 프로그래머스는 사람들의 질문 내용을 보면 왠만한 오류에 대한 질의가 이미 오가서 좋다 :)

아무튼 그래서 long으로 바꿔주고 재귀함수 돌리니까 정답!

`참고할 만한 풀이`

```java
public int collatz(int num) {
  long n = (long)num;
  for(int i =0; i<500; i++){      
    if(n==1) return i;
    n = (n%2==0) ? n/2 : n*3+1;            
  }
  return -1;
}
```

궂이 재귀를 쓰지 않아도 되었구나…? (머쓱)
삼항연산자 사용하니 매우매우 깔끔하다!

for 문을 사용해 i로 cnt를 카운트하고, i가 500이 넘는 시점에서는 포문을 빠져나오게 해 i를 리턴해버리기! 짱이당

##27. 하샤드 수

문제에서 특정 값을 파라미터로 받고, 마지막에 답을 출력할 때 그 파라메터 값을 사용해야 하는 경우! 코드 내에서 해당 파라미터 값을 막 조작해서 결과적으로 마지막에 답을 출력하는 파라메터 값이 처음 받았을 때 그대로인지 항상 생각을 해야한다.

`내 풀이`

```java
class Solution {
  public boolean solution(int x) {
        int num = 0;
        int temp = x; //파라메터 값을 받아둔다.

        while(x!=0) {
            num += x%10;
            x = x/10;
        }

        return (temp%num==0)?true:false;
  }
}
```

parseInt 사용해서 자릿값을 구할 수도 있다! 위에서는 `/` 와 `%`를 사용했지만, 메서드를 사용해서 풀어보자.

**[참고] tring을 기본 자료형 또는 wrapper class로 변환하는 법**

```java
String str = "100";
int i = Integer.parseInt(str); //기본 자료형
Integer i = Integer.valueOf(str); //wrapper class
```

**[참고] int를 String Array로 변환하기**

```java
int x = 1234;
//방법1) valueof를 통해 int를 string으로 변환(.getClass() 해보면 valueOf가 String을 리턴한다는걸 알 수 있다)한뒤 .split("")을 통해 한놈씩 String array로!

String[] arr = String.valueOf(x).split("");

//방법2) x에다 ""를 더해 int를 string으로 변환한뒤 마찬가지로 .split("")을 통해 한놈씩 String array로!
String[] arr = (x+"").split("");

```

```java
class Solution {
  public boolean solution(int x) {
		int num = 0;
		String[] arr = String.valueOf(x).split("");
		for(String st : arr) {
			num += Integer.parseInt(st);
		}
		return (x%num==0)?true:false;
  }
}
```

이것보다 나누기로 한 첫번째 풀이가 좀 더 빠르다! :) 히히 굳



## 28. 핸드폰 번호 가리기

```java
class Solution {
  public String solution(String phone_number) {
		StringBuilder sb = new StringBuilder(phone_number);
		for(int i=0; i<sb.length()-4; i++) {
			sb.replace(i, i+1, "*");
		}
		System.out.println(sb.toString());
		return sb.toString();
  }
}
```

sb도 array처럼 0부터 시작한다는거!
또, replace는 end index를 포함하지 않는다는거! (end index 이전까지임)

```java
//처음부터 끝까지 다 바꾸고 싶으면
String st = "027778888";
StringBuilder sb = new StringBuilder(st);
System.out.println(sb.replace(0, sb.length(), "짜잔").toString());
//처음부터 마지막 1자리 전까지 다 바꾸고 싶으면
System.out.println(sb.replace(0, sb.length(), "짜잔").toString());

//substring도 마찬가지!
//insert도 마찬가지! 배열처럼 인덱스를 사용하되 sb.length()는 말그대로 해당 index를 말한다기보단 맨 마지막 끝자리를 표현한다고 생각하면 될듯
//단 charAt(sb.length())하면 Outofindex 에러 나니까 주의
```

처음에 마지막 4자리만 가리라는 건줄 알고 실수했는데, 알고보니 4자리 제외한 나머지 전부라서 replace를 활용했다. i,i+1로 인덱스를 주면 딱 i부분만 바뀜

`참고할 풀이`

```java
char[] ch = phone_number.toCharArray();
for(int i = 0; i < ch.length - 4; i ++){
  ch[i] = '*';
}
return String.valueOf(ch);
```

StringBuilder 안쓰고 charArray로 바꾼 후  한글자 한글자 바꿔주었다! 깔끔쓰

`풀이 참고해서 다시 푼것`

```java
char[] arr = phone_number.toCharArray();
for(int i=0; i<arr.length-4; i++) {
  arr[i] = '*';
}
// return arr.toString(); 하면 안된다!! 고유값 나옴
return String.valueOf(arr); //String.valueOf를 사용해줘야함!
```

System.out.println 쓸때 toString은 조심해야한다.

일단 toString은 primitive data type에는 쓸 수 없다. primitive data type을 String으로 변환하고 싶으면 `String.valueOf`나 각 wrapper class의 parseInt나 valueOf 를 사용

StringBuilder은 toSting 하면 string value값이 나오지만, charArr이나 나들ㄴ

## 29.행렬의 덧셈

이차원 배열 개념이 조금 헷갈렸다!

```java
int[][]arr = new int [행갯수][열갯수];
```

```java
int[][] answer = new int[arr1.length][arr1[0].length];
//행의갯수, 열의갯수! 이차원 배열이라고 무조건 int[2][i] 인줄 착각했다...[3][2] 이런 것도 있을 수 있는거지! 길이2짜리 배열이 3개 들어있는 2차원배열!! 조심조심~~!!

for(int i=0; i<arr1.length; i++) {
  for(int j=0; j<arr1[0].length; j++) {
    answer[i][j] = arr1[i][j]+arr2[i][j];
  }
}

return answer;
```
다른 사람들도 비슷하게 푼듯. 2차원 배열 다시 한번 공부할 수 있어서 굳

## 30. x만큼 간격이 있는 n개의 숫자

`내 풀이`

```java
import java.util.Arrays;

public class XintervalNnum {
	
	public static long[] solution(long x, int n) {
	    long[] answer = new long[n];
	    if(x!=0) {
		    for(int i=0; i<n; i++) {
		    	answer[i] = x*(i+1);
		    }
		    return answer;	    	
	    } else {
	    	Arrays.fill(answer,0);
	    	return answer;
	    }
	}
}
```

이 문제 좀 이상함. 문제에선 x의 범위가 int를 넘지 않는데, long으로 고쳐줘야 에러가 안남.

무튼, 예외처리 생각해보니까 할 필요가 없었네…다시다시!

```java
class Solution {
  public long[] solution(long x, int n) {
	    long[] answer = new long[n];
	    answer[0] = x;
	    for(int i=1; i<n; i++) {
	    	answer[i] = answer[i-1]+x;
	    }
	    return answer;
  }
}
```

훨씬 깔끔하다!

## 31. 2018 서머코딩

```java
import java.util.Arrays;

class Solution {
  public int solution(int[] d, int budget) {
      
		Arrays.sort(d);
		int answer = 0;
      
		for(int i : d) {
			if(budget-i>=0) {
			budget -= i;
			answer++;
			}
		}
      
	    return answer;
  }
}
```

작은 애들부터 채우면 최대한 많이 지원할 수 있고, 예산을 넘지 않는 선에서만 지원하도록 하면 된다!