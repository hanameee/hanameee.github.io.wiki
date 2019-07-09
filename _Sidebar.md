# 복습의 시간 ^_^

## 1. 필수 알고리즘

**[에라토스테네스의 체]**
소수 구하기나 약수 구하기에서 사용하는 알고리즘!
```java
import java.util.Arrays;

class Solution {
  public int solution(int n) {
      int answer = 0;
      boolean[] isPrime = new boolean[n+1];
      Arrays.fill(isPrime,true);
      for(int i=2; i<=Math.sqrt(n); i++){
          for(int j=2*i; j<=n; j+=i){
              isPrime[j]=false;
          }
      }
      for(int i=2; i<n+1; i++){
          if(isPrime[i]){
              answer++;
          }
      }

      return answer;
  }
}
```
**[최대공약수, 최소공배수 알고리즘]**
최대공약수는 유클리드 호제법을 이용해서 재귀로 풀면 가장 깔끔하다.
최소공배수는 최대공약수를 구하면 딸려온다!

```java
public int gcd(int a,int b){
  //두 수의 대소를 꼭 비교해줘야 한다는 점
  if(a>b)
    //a에서 b를 나눈 나머지로, 나머지 없이 다 나눠떨어질 때까지 끊임없이 나눠나간다
    return (a%b==0)? b:gcd(b,a%b);
  else 
    return (b%a==0)? a:gcd(a,b%a);
}

//만약 이미 p,q 대소비교가 되어있다면 이렇게도 작성할 수 있다! (p>q일때)
public static int gcd(int p, int q) {
  if(q==0) return p;
  return gcd(q, p%q);
}
```



## 2. 필수 메서드

**[문자열 관련]**

일치 여부

```java
String test = "hello my name is";
String test2 = "hello my name";
test.equals(test2); //false (==쓰면 안되는 것 주의)
test.contains("hello") //true
```



**[정렬 관련]**

`기본 배열 오름차순 정렬`

```java
import java.util.Arrays;
Arrays.sort() //int,char,String... 다 정렬할 수 있다!
```

기본적으로 Array 가 제공하는 sorting 기능은 오름차순이다.
Array가 제공하는 정렬 customization 하는 것도 가능한데 - 내림차순으로 하고 싶으면 Comparable 의 compareTo를, 다른 정렬기준을 사용하고 싶다면  Comparator의 compare을 Override해줘야 한다.

`int 배열 내림차순 정렬`

```java
int[] B = new int[5];
//일단 오름차순 정렬
Arrays.sort(B);

ArrayList<Integer> Blist = new ArrayList<>();
for(int i : B) {
  Blist.add(i);       	
}

Collections.sort(Blist);
//ArrayList는 Collections.sort를 사용하면 된다!
Collections.reverse(Blist);
//ArrayList엔 reverse 함수가 있다!
for(int i=0; i<Blist.size(); i++) {
  B[i] = Blist.get(i).intValue();
}
```

`String 내림차순 정렬` : comparator override 해서!

```java
//String 내림차순 해주기
Arrays.sort(dscArr, new Comparator<String>() {
  @Override
  public int compare(String o1, String o2) {
    return (-1)*o1.compareTo(o2);
    //혹은 o2.compareTo(o1) 해도 되고
  }
});

//이 방법도 있다
Arrays.sort(strArr,Collections.reverseOrder());
```



**[형변환]**
```java
String string = "hello";
String stringint = "12345";

String[] stringArr = {"h","i"};
StringBuilder sb = new StringBuilder("iamgroot");

char ch = 'c';
char[] chArr = {'c','h'};
int integer = 123;
int[] intArr = {1,2,3};

// char > String
String.valueOf(ch);
Character.toString(ch);

// int > String
String.valueOf(integer);

// sb > String
sb.toString();

// String > String[]
string.split("");

// String > char[]
char[] stringcharArr = string.toCharArray();
System.out.println(stringcharArr);

// char[] > String
System.out.println(Arrays.toString(chArr)); //배열을 그대로 문자열 형태로 출력 "[c, h]" chArr은 그대로
System.out.println(String.valueOf(chArr)); //배열을 합쳐서 문자열 형태로 출력하기 - 유일하게 chArr만 된다!! 
//String > integer
Integer.parseInt(stringint); //리턴값이 int형
Integer.valueOf(stringint); //리턴값이 Integer형 (wrapper class)


// Integer > int
Integer A = 1;
int intA = A.intValue();

//integer > char[]
String intString = (integer+"");
char[] intStringArr = intString.toCharArray();
for(char i : intStringArr) {
	System.out.println(i);			
}

// intArr > String
Arrays.toString(intArr); //intArr엔 변화 없음. 새로운 변수에 할당해줘야함. 
System.out.println(Arrays.toString(intArr)); //배열을 문자열 형태로 출력하기 "[1, 2, 3]"

String nullstring = "";
for(int i : intArr) {
	nullstring += i;
}
System.out.println(nullstring); //배열을 합쳐서 문자열 형태로 출력하기
// intArr > StringArr
```
```java
//Integer형 ArrayList를 Int형 Array로 리턴하고 싶을때
//방법1. for문 통해 하나하나 .intValue 활용해 더해준다!
ArrayList<Integer> ans = new ArrayList<>();
int[] answer = new int[ans.size()];
for(int i=0; i<ans.size(); i++) {
  answer[i] = ans.get(i).intValue();
}
//방법2. 람다식 활용
//우선 Integer형 ArrayList를 Integer형 Array로 바꿔주고 (toArray사용)
Integer[] answerInt = answerList.toArray(new Integer[answerList.size()]);
//mapToInt를 사용해 int 값으로 바꿔준 후 toArray!
int answer[] = Arrays.stream(answerInt).mapToInt(Integer::intValue).toArray();
```



## 3. 그냥 생각

- 작은 문제로 쪼개서 생각해보자 (ex. N개의 최소공배수)
- psudo code로 먼저 짜고 하자. 무조건 짧다고 좋은게 아니라, 논리적으로 깔끔해야 한다.
- 배열의 Index와 value 값, 갯수를 조심하자 - 써가면서 풀자
- 제한사항 (배열 length라던가, 정수 크기라던가!) 조심하자



## 4. 시간을 줄이기 위한 몸부림

**[input 받는 문제가 있다면?]**

Scanner보다 BufferedReader을 사용하면 시간을 줄일 수가 있어요!

```java
import java.util.*;
import java.io.*;

public class Main {
	public static void main(String args[]) throws IOException {
		BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
		
		//readLine()이용해 String 형태로 개행문자(엔터)까지 포함해 한줄을 통째로 입력받아 int로 형변환
		int a = Integer.parseInt(br.readLine());
 
	 //스트링 토크나이저를 이용해 readLine()을 통해 한 줄을 한번에 입력받은것을 띄어쓰기(" ")를 기준으로 쪼갬
    StringTokenizer st = new StringTokenizer(br.readLine(), " ");
    int a = Integer.parseInt(st.nextToken());
    int b = Integer.parseInt(st.nextToken());
  }
}
```

**[꼭 자료구조를 써야 하나 가슴에 손을 얹고 생각해보자]**
괄호 찾기 문제 - 꼭 스택을 사용해야 하나? 그렇다면, string 대신 char을, array대신 linkedlist를!

```java
//스택 안쓰고 int로도 이렇게 할 수가 이써요!
class Solution {
    boolean solution(String s) {
    	int sum = 0;
    	for(int i=0; i<s.length(); i++) {
    		if(s.charAt(i)=='(') {
    			sum++;
    		} else {
    			if(sum==0) {
    				return false;
    			} else {
    				sum--;
    			}
    		}
    	}
    	return (sum==0)?(true):(false);
    }
}
```

