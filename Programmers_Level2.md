## 1. 2018 윈터코딩

```java
public static int solution(String skill, String[] skill_trees) {

  char[] skillArr = skill.toCharArray();

  for(int i=0; i<skill_trees.length; i++) { //스킬트리 갯수만큼 탐색
    int[] cnt = new int[skill_trees[i].length()]; //탐색할 스킬트리 사이즈 만큼의 int 배열
    char[] sktArr = skill_trees[i].toCharArray(); //탐색할 스킬트리 요소 사이즈의 char 배열. 맨 처음은 {B,A,C,D,E}
    for(int j=0; j<skill_trees[i].length(); j++) { //스킬트리 한 요소의 한 알파벳씩 탐색. 맨 처음은 B
      for(int a=0; a<skillArr.length; a++) { //skill 글자 하나씩 가져와서
        if(skillArr[a] == sktArr[j]) { //알파벳 하나가 그 skill 글자랑 같으면
          cnt[j]++; //카운트를 늘린다
        }
      } //한 알파벳 검증 완료
    } //스킬트리 한 요소 검증 완료

    //cnt배열에서 0인 애들은 볼 필요 없으니, cnt 배열의 인덱스 정보를 가지고 skill tree를 새롭게 만들어준다

    StringBuilder sb = new StringBuilder();

    for(int b=0; b<cnt.length; b++) {
      if(cnt[b]==1) {
        sb.append(sktArr[b]);
      }
    }

    skill_trees[i] = sb.toString();		
  }
  //새로운 skill_tree로 변경 완료

  for(String plz : skill_trees) {
    System.out.println(plz);
  } 

  //이제 조건에 부합하는지 볼 차례
  int answer = 0;
  for(String st : skill_trees) {
    char[] check = st.toCharArray();
    int anscnt = 0;
    for(int i=0; i<check.length; i++) {
      if(check[i]==skillArr[i]) {
        anscnt++;
      }
    }
    //			System.out.println(anscnt+" "+check.length);
    if(anscnt==check.length) {
      answer++;
    }
  }

  System.out.println(answer);
  return answer;
}
public static void main(String[] args) {

  String skill = "CBD";
  String[] skill_trees = {"BACDE","CBADF","AECB", "BDA"};
  solution(skill,skill_trees);
  //result	2
}
```

진짜 ㄹㅇ엄청난 노가다를 통해 풀었다. 무려 3중 포문에…대체 포문이 몇개야…절대 이렇게 푸는건 아닐거라는 확신이 있었으나 아는게 없어서 어쩔 수 없어따...

일단 간략하게 말하자면 skill 에 없는 알파벳 (힐링등 기타 스킬) 을 싹다 제거하고 (제거하는 방법은 cnt 라는 skilltree[i] 요소와 길이가 같은 배열 이용 - sb에서 skill과 겹치는 index의 char만 add하는 식으로 - 왜? sb는 없애면 자동으로 list가 당겨져서 삭제가 아닌 추가를 이용해야함)

그리고 나서 새로운 skill tree는 힐링스킬등이 다 사라진 삭제이므로 적어도 자신의 길이 내에서는 (CDB 중 CD만 있는건 상관 없다. 완전히 일치하진 않아도 배열 용량 내에서 순서만 맞으면 되니까!) skill 배열과 완전히 똑같아야 한다.

이 부분이 또 난관이어서 좀 지저분하게 풀었다. 지금 생각하니 substring 썼으면 좀 더 깔끔했을듯

많은 공부가 필요할 것 같다.

`참고할 풀이`

Level 2부터는 사람들의 풀이가 꽤나 다양하다!

```java
import java.util.*;

class Solution {
    public int solution(String skill, String[] skill_trees) {
        int answer = 0;
        ArrayList<String> skillTrees = new ArrayList<String>(Arrays.asList(skill_trees));
        Iterator<String> it = skillTrees.iterator();

        while (it.hasNext()) {
            if (skill.indexOf(it.next().replaceAll("[^" + skill + "]", "")) != 0) {
                it.remove();
            }
        }
        answer = skillTrees.size();
        return answer;
    }
}
```

**배울점 1 - ArrayList 활용법 복습과 iterator**

`사용법`

```java
//Array를 List로
ArrayList<String> List = new ArrayList<>(Arrays.asList(array));
//index를 자동으로 관리해주는 Iterator
Iterator<Integer> itr = list.iterator();
while( itr.hasNext() ) {
  list.get( itr.next() );
}
```

`Iterator의 구성`

- boolean hasNext();

   읽어 올 요소가 남아있는지 확인하는 메소드이다. 있으면 true, 없으면 false를 반환한다.

- Object next();

   다음으로 읽어 온 요소를 반환한다.

- void remove();

  next()로 읽어 온 요소를 삭제한다. 따라서 next() 를 호출한 다음에 remove() 를 호출해야 한다. (선택적 기능이라 사용해도 그만 사용하지 않아도 그만)

  

**배울점 2 - replaceAll** (String 인스턴스가 가지는 메서드)

https://coding-factory.tistory.com/128

문자열 치환에 유용한 메서드인것 같다! replace, replaceAll, replaceFirst 등등... (String 변수, String 배열에서 많은 양의 데이터들이 들어가 있을경우 내가 바꾸고자 하는 값만 골라서 바꾸는 법!)

replaceAll이라는 생소한 친구는, 정규식을 활용해서 string을 한꺼번에 바꿀 수 있는 메서드인것 같다. 항상 String을 사용할 때 char array로 변형시켜서 한땀 한땀 수정했었고, 그게 코드를 복잡하게 하는 원인이었는데…!

코드 길이를 진짜 무슨 1/10로 줄여놨네 이사람은! 정규식을 알면 세상이 이렇게 편리해지는 것을…흑

```java
while (it.hasNext()) { //skillTree에 더 탐색할 게 있을때까지
  if (skill.indexOf(it.next().replaceAll("[^" + skill + "]", "")) != 0) //skillTree에서 지금 탐색하고 있는 요소에서 [^CBD] 즉 CBD를 제외한 애들을 삭제 - 그럼 CBD 패턴에 속한 글자들만 남겠지?
//조건을 만족하려면 replace후의 it.next()는 반드시 CBD 든 CB든 C든 상관없지만 길이 내에서만큼은 skill과 동일해야함
//나는 이걸 ansnum++ 이런 식으로 찾았지만 이 사람은 skill.indexOf(패턴) 으로 했네!
  { 
    it.remove();
  }
}
```

`skill.indexOf(패턴)` 의 위대함을 느껴야 한다.
패턴이 뭐든지, 걔가 조건에 부합하려면 무조건 지 length 내에서는 skill과 부합해야 한다.
**indexOf는 특정 subString을 포함하는지 안하는지 찾기에 매우 유용!** 이 점을 활용했네. 진짜 개쩐디..

**배울점 3 - String에서도 탐색이 가능하다는 거** 

왜 String을 과소평가했지…? String에서도 subString, charAt, **indexOf** 다 가능한데…!
특히 indexOf를 통해 특정 문자열이 특정 subString을 포함하는지 안하는지를 알 수 있는 거시다. 왜? 특정 subString이나 문자열을 포함하면 그 문자열이 등장하는 가장 첫 index를 알려주고, (탐색을 시작할 index도 지정할 수 있음) 그 문자열이 등장하지 않으면 -1을 리턴하기 때문에!!!

```java
String test = "hellomynameishannah"
System.out.println(test.indexOf(hello)) //0을 리턴
System.out.println(test.indexOf(banana)) //-1을 리턴 (그런건 없어야~)
//skill.indexOf(str, fromIndex) 로 탐색 시작할 index 지정도 가능!
System.out.println(test.indexOf(na,10)) //na가 앞에 나오긴 하지만, 탐색 시작 index가 10이므로 두번째 발견 인덱스인 16을 리턴
```



## 느낀점

일단 놀랍게도 로직은 똑같다. ㅠㅠㅠㅠㅠㅠ 패턴에 부합하지 않는 애를 삭제하고, 그리고 남은 패턴은 skill과 같은 인덱스 까지는 무조건 일치해야 조건에 부합한다는 로직!

다만 그걸 구현하는 방식이 나는 너모 무식했고 저 식은 너무 예뻤던 것.

특히 몰라서 크리티컬 했던 부분들은 **ArrayList에서 iterator을 사용해 자동으로 인덱스를 관리**하는 것, **String에서 replaceAll을 통해 패턴에 부합하지 않는 애를 한번에 삭제**하는 것, indexOf를 통해 조건에 부합하는지 찾아내는 것.

ArrayList를 활용해 While(isNext)로 skill tree를 하나씩 돌면서, 알파벳을 하나씩 탐색할 필요도 없이 string(SKILL TREE)과 string (SKILL)을 바로 비교해버려서 결과적으로는 반복문 하나로 끝내버린 것!

이게 알고리즘의 위대함이구나 흑흑 진짜 갈길이 멀다.

`다른 풀이도 한번 볼것`



##2. 탑

`내 풀이`

왜 문제 분류가 스택/큐일까? 하핫?

```java
class Solution {
    public int[] solution(int[] heights) {
        int[] answer = new int[heights.length];
        for(int i=answer.length-1; i>0; i--) {
        	for(int j = i-1; j>=0; j--) {
        		if(heights[j]>heights[i]) {
        			answer[i]=j+1; //2번째 탑이면 index 1을 리턴하는게 아니라 2를 리턴
        			break;
        		}
        	}
        }
        return answer;
    }
}
```

문제 답에 index를 요구하는게 아니라서 출력값 다시 한번 확인한 후 수정하는 작업을 거쳐줘야했다!

`참고할 풀이 (스택 사용)`

```java
import java.util.*;

class Solution {
    class Tower {
        int idx;
        int height;

        public Tower(int idx, int height) {
            this.idx = idx;
            this.height = height;
        }

        @Override
        public String toString() {
            return "idx : " + idx + " height : " + height;
        }
    }

    public int[] solution(int[] heights) {
        Stack<Tower> st = new Stack<>();
        int[] answer = new int[heights.length];

        for (int i = 0; i < heights.length; i++) {
            Tower tower = new Tower(i + 1, heights[i]);
            int receiveIdx = 0;

            while (!st.isEmpty()) {
                Tower top = st.peek();

                if (top.height > tower.height) {
                    receiveIdx = top.idx;
                    break;
                }

                st.pop();
            }

            st.push(tower);
            answer[i] = receiveIdx;
        }

        return answer;
    }
}
```

나쁘지 않게 풀었쥬? 갠춘했쥬?



## 3. 124나라의 숫자

```java
class Solution {
	  public static String solution(int n) {
	      
          String ans = "";
	      
		  int idx = arr124(n)[0];
		  int num = arr124(n)[1];

		  int[] answer = new int[idx+1];
		  
		  if(idx==0) {
			  int a = num%3;
			  if(a==1) {
				  answer[idx] = 1;
			  } else if(a==2) {
				  answer[idx] = 2;
			  } else if(a==0){
				  answer[idx] = 4;
			  }
			  
	      for(int i : answer) {
	    	  ans += i;
	      }
              
	      System.out.print(ans);
	      return ans;			    
		  }
		  
		  for(int i=idx; i>=0; i--) {
			  int a = (int)(num/Math.pow(3, i));

			  if(a==0) {
				  answer[idx-i] = 1;
			  } else if(a==1) {
				  answer[idx-i] = 2;
			  } else if(a==2){
				  answer[idx-i] = 4;
			  }
			  
			  num = (int)(num%Math.pow(3, i));
		  }			  
		  
	      for(int i : answer) {
	    	  ans += i;
	      }
	      return ans;      
	  }

	  
	 public static int[] arr124(int x) {
		 int[] arr = new int[2];
	     int temp = 0;
	     int i = 0;
	     
	     if(x<=3) {
	    	 arr[0] = 0;
	    	 arr[1] = x%3;
	    	 return arr;
	     }
	     
	     while(temp+Math.pow(3,i+1)<=x) {
	    	 temp += (int)Math.pow(3, i+1);
	    	 i++;	    	 
	     }
	     
		 arr[0] = i;
		 arr[1] = x-temp-1;
		 
		 return arr;
	 }
}
```

진짜 뭐한거냐…? 몇시간 동안 푼거냫ㅎㅎㅎㅎㅎㅎ…토하는 줄 알았따. 괜히 이상한 로직에 꽃혀가지고…진짜 모하냐…내가 장담하건대 이 문제 세상에서 제일 어렵게 푼 사람 나야나.

결국 이해 안됨. 내일 다시봐야될 듯 > n진법 문제 풀면서 다시 보자



## 4. 기능개발

```java
package Level2;

import java.util.Queue;
import java.util.LinkedList;
import java.util.ArrayList;


class FeatureDevelopment {
	
	static class Feature {
		public int date;
		public int idx;
		
		public Feature(int idx, int progress, int speed) {
			this.idx = idx;
			this.date = (int)Math.ceil(((100-progress)/speed));
		}
	}
	
    public static int[] solution(int[] progresses, int[] speeds) {
    	ArrayList<Integer> answer = new ArrayList<>();
    	Queue<Feature> que = new LinkedList<>();
    	int cnt = 1;
    	
    	for(int i = 0; i<progresses.length; i++) {
    		Feature feature = new Feature(i+1,progresses[i],speeds[i]);
//    		System.out.println(feature.idx+"번째 "+feature.date);
    		
    		while(!que.isEmpty()) {
    			Feature rear = que.peek();
    			if(rear.date > feature.date) {
    				//출시 못되는 경우 (새로 들어오는 애가 젤 앞에 있는 애보다 빠를 경우)
    				cnt++;
    				break;
    			} if(rear.date <= feature.date) {
        			//출시 가능한 경우 (새로 들어오는 애가 젤 앞에 있는 애보다 느린 경우)
    				//기존에 쌓인 애들을 내보내고 새로운 애를 추가한다
    				answer.add(cnt);
    				while(cnt>0) {
    					que.poll();
    					cnt--;
    				}
    				//다 내보내고 큐는 비게 된다
    			} 
    		}	
    		que.offer(feature);
    		if(i==progresses.length-1) {
    			answer.add(1);
    		}
    	}	
    	
    int[] a = new int[answer.size()];
    for (int i=0; i < a.length; i++)
    {
        a[i] = answer.get(i).intValue();
    }
    
//    for(Integer plz : a) {
//    	System.out.print(plz+"입니다");
//    }
    
    return a;	
    }

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int[] progresses = {93,30,55};
		int[] speed = {1,30,5};
		solution(progresses,speed);
//		solution(progresses,speed);
		//result [2,1]
	}
}
```

뭐가 문제인걸까…모르겠다ㅠㅠ

```java
package Level2;

import java.util.ArrayList;
import java.util.Arrays;


class FeatureDevelopment {
	
	static class Feature {
		public int date;
		public int idx;
		
		public Feature(int idx, int progress, int speed) {
			this.idx = idx;
			this.date = (int)Math.ceil(((100-progress)/speed));
		}
	}
	
    public static int[] solution(int[] progresses, int[] speeds) {
  			
    	ArrayList<Integer> fList = new ArrayList<>();
    	ArrayList<Integer> ansList = new ArrayList<>();
    	
    	for(int i=0; i<progresses.length; i++) {
        	int date = (int)Math.ceil(((100-progresses[i])/speeds[i]));
    		fList.add(date);
    	}
    	
    	int currentDate = fList.get(0);
    	int cnt = 1;
    	for(int i=1; i<fList.size(); i++) {
        		if(fList.get(i)<currentDate) { //지금 보는 애가 currentDate보다 작을 경우 (배포못함)
        			cnt++;
        			if(i==fList.size()-1) {
        				ansList.add(cnt); //마지막 애라면 배포
        			}
        		}else {
        			ansList.add(cnt); //지금 보는 애가 currentDate보다 클 경우 (배포함)
        			currentDate = fList.get(i);
        			cnt=1;
        			if(i==fList.size()-1) {
        				ansList.add(cnt); //마지막 애라면 배포
        			}
        		}  			
    		}
    	
    	int[] a = new int[ansList.size()];
    	for(int i=0; i<a.length; i++) {
    		a[i] = ansList.get(i).intValue();
    	}
    	
    	System.out.println(Arrays.toString(a));
    	return a;	
    	
    	}


	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int[] progresses = {40, 93, 30, 55, 60, 65};
		int[] speed =  {60, 1, 30, 5 , 10, 7};
		solution(progresses,speed);
	}

}
```

일단 모르겠으니 Pass

```java
import java.util.ArrayList;

class Solution {
    public int[] solution(int[] progresses, int[] speeds) {
    	int[] days = new int[speeds.length];
    	ArrayList<Integer> ansList = new ArrayList<>();
    	for(int i=0; i<speeds.length; i++) {
    		days[i]= (int)Math.ceil((100-progresses[i])/speeds[i]);
    	}
    	int current = days[0];
    	int cnt = 1;
    	for(int i=1; i<days.length; i++) {
    		if(days[i]<=current) {
    			cnt++;
    		} else {
    			current = days[i];
    			ansList.add(cnt);
    			cnt = 1;
    		}
    	}
    	
    	if(cnt!=0) {
    		ansList.add(cnt);
    	}
    
        int[] answer = new int[ansList.size()];
        for(int i=0; i<answer.length; i++) {
        	answer[i] = ansList.get(i).intValue();
        }

        return answer;
    }
}
```

띠용…?

쉽게 풀 수 있는 문제여따.

## 5.쇠막대기

네 이것도 못풀었습니다. 개어렵네요진짜. ㅎ

```java
package Level2;
import java.util.ArrayList;
public class SteelStick {

    public static int solution(String arrangement) {
		int leftNum = 1;
		int rightNum = 0;
		int lazor = 0;
		int answer = 0;
		//0인덱스는 무조건 ( 로 시작
		
    	for(int i=1; i<arrangement.length(); i++) {
            System.out.println(i+"탐색중--현재 알파벳은 "+arrangement.charAt(i));
    		char ch = arrangement.charAt(i);
    		char prevch = arrangement.charAt(i-1);
    		
    		while(leftNum!=rightNum || leftNum==0) {
            	if (ch=='(') {
            		leftNum++;
            		break;
            	} else if (ch==')' && prevch=='(') {
            		lazor++;
            		leftNum--;
            		break;
            	} else {
            		rightNum++;
            		answer += (lazor+1);
            		System.out.println("**쇠막대기 갯수에 "+(lazor+1)+" 추가!**");
            		break;
            	}
    		}
            System.out.println("( 갯수:"+leftNum+" 레이저 갯수:"+lazor+" ) 갯수:"+rightNum);
    		
    		if(leftNum==rightNum && lazor>0) {
    			if(leftNum!=0) {
        			answer += (lazor+1);
        			System.out.println("쇠막대기 갯수에 "+(lazor+1)+" 추가!");    				
    			}
    			leftNum = 0;
    			rightNum = 0;
    			lazor = 0;
    		}		
    }
    System.out.println(answer);
    return answer;
    }
    
	public static void main(String[] args) {
		String arrangement = "()(((()())(())()))(())";
		solution(arrangement);
	}

}
```

안되겠다…스택으로 풀어야 하는구나
도저히 모르겠다ㅠㅠ찾아보기

### 배울점1. 레이저를 헷갈리게 굳이 () 로 놔둘 필요가 없었다. replaceAll으로 바까주면 되어따

( 나 ) 는 나무들의 끝과 시작을 트래킹하는데 쓰이기때문에, 레이저도 같은 기호를 사용하면 갯수를 셀때나 헷갈린다. 이럴땐 어떻게 피하지…? 어떻게 피해서 계산하지…? 를 생각하는게 아니라 그냥 ()를 다른 기호로 바까버리면 되는 것!

**[replace 랑 replaceAll의 차이]**

```java
https://djusti.tistory.com/8
```

### 배울점2. 레이저의 갯수를 세는게 중요한게 아니라, 레이저가 나올 때 나무들이 잘리는거라 레이저가 난오는 타이밍에 쌓인 나무들의 갯수를 아는 것이 중요!

관점이 달랐던 것 같다. 너무 어렵게 풀었던 것 같다. **언제** Answer이 숫자가 늘어나는지 (=레이저가 나올 때) **언제** 쇠막대기 하나가 끝나는지를 조금 더 생각했으면 더 쉽게 풀 수 있었을 것.

`다른 사람 코드 참고해서 푼 풀이`

```java
import java.util.Stack;

class Solution {
    public int solution(String arrangement) {
    	Stack<Character> stk = new Stack<Character>();
    	String arr = arrangement.replace("()", "0");
    	//레이저를 0으로 바꿔준다
    	int answer = 0;
    	
    	for(int i=0; i<arr.length(); i++) {
    		if (arr.charAt(i)=='(') {
    			stk.push('('); //(를 만나면 스택에 쌓는다
    		} else if (arr.charAt(i)=='0') { //레이저를 만나면 지금까지 쌓인 나무의 갯수+1만큼 답에 추가 (잘린 나무들 갯수)
    			answer += stk.size();
    		} else { // ')'를 만나면 나무막대기 하나가 빠지는 거니까! pop해준다
    			answer += 1;
    			stk.pop();
    		}
    	}
    	return answer;
    }
}
```

일단 이해는 되었으나 수련이 필요합니당

`다시 푼 풀이`

```Java
class Solution {
    public int solution(String arrangement) {
        String[] arr = arrangement.replace("()","*").split("");
        int num = 0;
        int answer = 0;
        for(String st : arr){
            if(st.equals("(")){
                num++;
            } else if (st.equals(")")){
                answer++;
                num--;
            } else {
                answer += num;
            }
        }
        return answer;
    }
}
```



## 6. H-index

않이…개어렵다고요…모르겠다고여 시밥마

```java
package Level2;
import java.util.Arrays;

public class H_index {
	
    public static int solution(int[] citations) {

    	Arrays.sort(citations);
    	int answer = 0;
    	for(int i=citations.length-1; i>=0; i--) {
    		if(citations[i]<=citations.length-i) {
    			answer = citations[i];
    			break;
    		}
    	}
    	System.out.println(answer);
        return answer;
    }
    
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int[] citations = {22,42};
		solution(citations);
	}

}
```

나 뭐 잘못해찌...

`참고 코드` https://stroot.tistory.com/114

```java
import java.util.Arrays;
class Solution {
    public int solution(int[] citations) {
        
        int answer = 0;
        Arrays.sort(citations);
 
        for (int i = 0; i < citations.length; i++) {
            int h = citations.length - i;
 
            if (citations[i] >= h) {
                answer = h;
                break;
            }
        }
        return answer;

    }
}
```

zonna 간단하네 후 빡친다 또
일단 이해는 되었고 접근도 어느정도 비슷하게 한 것 같으나 내 예전 코드가 뭐가 틀렸는지 완벽하게는 모르겠다. 아직 반례 찾아내는 법이 어려운 것 같음.



## 7. 가장 큰 수

정렬 기준 만들기 Comparable, Comparator, CompareTo, Compare 하아아ㅏ개어렵쬬?

생각 못했음. 아예 wtf 스러웠음. 않이..자리수가 다른데 어케비교해요…거의 이느낌? ㅎ

**- Comparable : 기본 정렬기준을 구현하는데 사용.**

**- Comparator : 기본 정렬기준 외에 다른 기준으로 정렬하고자할 때 사용.** 

https://gmlwjd9405.github.io/2018/09/06/java-comparable-and-comparator.html

이 문제는 서로 다른 자릿수의 수를 비교할 때 s1+s2와 s2+s1을 비교기준으로 사용해야한다! 즉, 정렬 기준을 새롭게 설정해줘야 한다. 그래서 comparator 재정의가 필요한 것

```java
import java.util.Arrays;
import java.util.Comparator;

class Solution {
    public String solution(int[] numbers) {
    	//numbers 정수 배열을 string 배열로 바꿔준다
    	String[] nums = new String[numbers.length];
    	for(int i=0; i<nums.length; i++) {
    		nums[i] = String.valueOf(numbers[i]);
    	}
    	
    	
    	//compare 함수 오버라이드
    	Arrays.sort(nums, new Comparator<String>() {
    		@Override
    		public int compare(String s1, String s2) {
    			//내림차순으로 변경, 정렬기준 재정의
    			return ((s2+s1).compareTo(s1+s2));
    		}
    	});
    
    	//내림차순이므로 정렬했을 때 0으로 시작하면 다 0이란 소리 > 0000으로 프린트 되면 안되니깐!
    	//중복 불가라는 조건 없고, 0 안된다는 조건 없음
    	if(nums[0].equals("0")) {
    		return "0";
    	}
    	
    	StringBuilder sb = new StringBuilder();
    	for(String num : nums) {
    		sb.append(num);
    	}
    	
        String answer = sb.toString();
        return answer;
    }
}
```

언제쯤 이렇게 짤 수 있을까 T_T 분발하자 진짜로

일단 Compare 오버라이드 하는 것과 StringBuilder복습, 중복불가 및 0일때 0으로 프린또해야하는 조건 조심 배워갑니다!!

## 8. 전화번호 목록

뭐야…내힘으로 풀었어…졸라기분좋아…심지어 6점이나 먹어써…진짜 행복하다…이맛에 알고리즘 푸는구낳ㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎㅎ

```java
import java.util.Arrays;
import java.util.Comparator;

class Solution {
    public boolean solution(String[] phone_book) {
        boolean answer = true;
      
      //그냥 왠지 효율성을 위해 이렇게 해보고 싶었는데 유의미한지는 모르겠따. 아니지 유의미하구나!! 정렬이 안되어있으면 j=i+1이 성립이 안하니까 다 비교해줘야하니까!!
    	Arrays.sort(phone_book, new Comparator<String>() {
    		@Override
    		public int compare(String s1, String s2) {
    			return s1.length()-s2.length();
    		}
    	});
    	
        for(int i=0; i<phone_book.length; i++) {
        	for(int j=i+1; j<phone_book.length; j++) {
            //요게 코드의 핵심. substring index0~확인하는문자열길이만큼 으로 하면 접두언지 아닌지 파악 가능하니까!! 
            	if(phone_book[i].equals(phone_book[j].substring(0, phone_book[i].length()))) {
            		answer = false;
            		System.out.println(answer);
            		return false;
            	}
        	}
        }      
		System.out.println(answer);
        return answer;
    }
}
```

근데 더 잘 짠 풀이들이 한가득이군ㅎㅎ확인해보자

```java
class Solution {
    public boolean solution(String[] phoneBook) {
       for(int i=0; i<phoneBook.length-1; i++) {
            for(int j=i+1; j<phoneBook.length; j++) {
                if(phoneBook[i].startsWith(phoneBook[j])) {return false;}
                if(phoneBook[j].startsWith(phoneBook[i])) {return false;}
            }
        }
        return true;
    }
}
```

String 메서드 중 startsWith 메서드가 있다는 사실을 전혀! 몰랐네ㅋㅋㅋ



## 9. N개의 최소공배수

뭔가 핵 무식하게 푼 것 같긴 한데 최소공배수 또 까먹어써…뭔가 재귀로 예쁘게 푸는 방법이 있었던 것 같은데 ㅎ_ㅎ

```java
import java.util.Arrays;

class Solution {
	public static int solution(int[] arr) {
		Arrays.sort(arr);
		int powNum = 1;
		int LCM = arr[arr.length-1]*powNum;
		
		while(!isDivided(LCM,arr)) {
			//LCM 증가시키기
			powNum++;
			LCM = arr[arr.length-1]*powNum;
		}
	    return LCM;
	}
	
	public static boolean isDivided(int LCM,int[] arr) {
		boolean answer = true;
		for(int i : arr) {
			answer = true;
			if(LCM%i!=0) {
				return false;
			}
		}
		return answer;
	}
}
```

최소공배수는 무조건 최대값의 배수 형태로 이루어진다. 파라메터로 주어진 int[] 를 sort하면 기본값은 오름차순으로 정렬되므로 arr[arr.length-1] 값이 최대값!

isDivided 함수를 따로 빼서, LCM 값이 arr의 모든 요소로 나눠떨어지면 true, 아니면 false를 반환한다.

isDivided가 false면 LCM값을 증가시킨다. (주의 - 처음엔 pow가 곱셈인줄 알고ㅋㅋㅋ제곱을 해버렸다) 그리고 다시 while문을 체크할테니, true가 되기 전까지 계속 powNum이 올라가고 isDivided를 확인하는 과정이 이루어질것임!

`참고할 다른  풀이`

뭔가 예전에 GCDLCM했던 기억이 새록새록… 다른 사람들은 최대공약수를 활용해서 문제를 푼 것 같다!

```java
public static int solution(int[] arr) {
  Arrays.sort(arr);
  int lcm = arr[0]; 
  for(int i=1; i<arr.length; i++) {
    lcm = (lcm*arr[i])/gcd(lcm,arr[i]);
  }
  System.out.println(lcm);
  return lcm;
}

public static int gcd(int a,int b) {
  if(a>b) {
    return((a%b==0)?b:gcd(b,a%b));
  } else {
    return((b%a==0)?a:gcd(a,b%a));
  }
}
```

2개씩 쪼개서 생각했다! gcd를 구하는 법은 간단하니까 (유클리드호제법 활용 - 재귀) 앞에서부터 a,b의 최대공약수를 구하고, 최소공배수는 (a*b)/최대공약수 임을 활용해서 value에 최소공배수를 저장한다.

그렇게 다음 2개의 최소공배수, 또 다음 2개의 최소공배수…그렇게 for문이 끝날때까지 lcm을 업데이트 하는것!

내 위의 풀이보다 더 고르게 빠른 속도를 보여준당.



## 10. 최솟값 만들기

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;

class Solution{
    public int solution(int []A, int []B) {
        int answer = 0;
        Arrays.sort(A);
        Arrays.sort(B);
        
        ArrayList<Integer> Blist = new ArrayList<>();
        for(int i : B) {
            Blist.add(i);       	
        }
        Collections.reverse(Blist);
        for(int i=0; i<Blist.size(); i++) {
        	B[i] = Blist.get(i).intValue();
        }
        

        for(int i=0; i<A.length; i++){
        	answer += A[i]*B[i];
        }

        return answer;
    }
}
```

A는 오름차순으로, B는 내림차순으로 정렬한 뒤 같은 인덱스로 곱해서 더해주면 끝!
compare을 override하는 방법이 있었던걸로 기억하는데 뭔가 Integer이랑 int 변환이 복잡해서 그냥 **int 배열정렬 >arrayList로 변환 > collections.reverse 사용해서 역순정렬 > 다시 int Array로**
하는 과정을 거쳤다. 



## 11.최댓값과 최솟값

```java
import java.util.Arrays;
class Solution {
  public String solution(String s) {
		String[] arr = s.split(" ");
		int[] intarr = new int[arr.length];
		for(int i=0; i<arr.length; i++) {
			intarr[i] = Integer.parseInt(arr[i]);
		}

		Arrays.sort(intarr);
	    StringBuilder sb = new StringBuilder();
	    sb.append(intarr[0]+" "+intarr[arr.length-1]);
	    return sb.toString();
  }
}
```

모야…Level 2 맞아…? 띠요옹...
이것두 그냥 정렬해서 풀면 됨! 다만, String의 경우 - 가 들어가면 정확한 대소비교가 안되므로 integer로 가져와서 비교해야 함. String을 int로 가져오는건 **parseInt** 였지!

`참고할 다른 풀이`

```java
class Solution {
  public String solution(String str) {
        String[] tmp = str.split(" ");
        int min, max, n;
        min = max = Integer.parseInt(tmp[0]);
        for (int i = 1; i < tmp.length; i++) {
                n = Integer.parseInt(tmp[i]);
            if(min > n) min = n;
            if(max < n) max = n;
        }

        return min + " " + max;
  }
}
```

정렬 라이브러리 안쓰고도 깔끔하다…!



## 12. 피보나치 수

```java
class Solution {
	public static int solution(int n) {
		int st1 = 0;
		int st2 = 1;
		int answer = 1;
		
		for(int i=2; i<=n; i++) {
			answer = (st1 + st2)%1234567;
			st1 = st2;
			st2 = answer;
		}
		return answer;
	}
}
```

쪼오꼼 헤맸다. 배운 점은 재귀함수가 코드는 예쁠 수 있으나 시간이 효율적이지는 않다는 거!

재귀함수로 Fib 따로 함수 분리했다가 시간초과 먹었당. 쭈굴….

식을 종이에 써보면서 풀면 된다. 같은 코드라도 대입할 때는 **순서가 중요하므로** (st1=st2에 옮기고 나면 st1 값은 사라지니깐!) 이 점 항상 조심할것!



## 13. 올바른 괄호

히야. Streotype이 이렇게 무섭구나! 궂이 스택을 쓰지 않아도 되는 문제였구나!
나도 모르게 스택, 큐 이런걸 꼭 써야 한다고 생각하구 있었던 것 같다.

```java
import java.util.LinkedList;

class Solution {
    boolean solution(String s) {
    	LinkedList<Character> st = new LinkedList<Character>();
    	for(int i=0; i<s.length(); i++){
    		if(s.charAt(i)=='('){
    			st.push('(');
    		} else {
    			if(st.isEmpty()) {
    				return false;
    			} else {
    				st.pop();
    			}
    		}
    	}
    	return (st.isEmpty())?(true):(false);
    }
}
```

처음에 Stack과 String[] arr = s.split("") 을 썼다가 시간초과가 떠서
char이랑 linkedlist를 사용해서 시간을 좀 더 줄였지만 계속해서 효율성 1번에서 막힘.

포기하고 블로그를 찾아보니 이게 왠걸…스택을 안써도 깔끔하게 풀이가 가능하잖아?

```java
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

로직은 동일하지만 스택을 만들지 않고 int 변수 (sum) 하나로 하는거라서 훠어얼씬 효율적이다!
자료구조 좋지만, 효율성이 중요한 문제라면 궂이 안써야 할 상황에서 가져다 쓰는건 낭비다!



## 14. 다음 큰 숫자

Integer에 2진수, 8진수, 16진수 String으로 리턴해주는 메서드가 있다는 사실…! 개꿀!

```java
class Solution {
	public static int solution(int n) {
		
		int target = numOfOne (n);
		int answer = n+1;
		while(numOfOne(answer)!=target) {
			answer++;
		}
		System.out.println(answer);
	    return answer;
	}
	
	public static int numOfOne(int n) {
		int cnt = 0;
		String bi = Integer.toBinaryString(n);
		for(int i=0; i<bi.length(); i++) {
			if(bi.charAt(i)=='1') {
				cnt++;
			}
		}
		return cnt;
	}
}
```

그..근데..더 쩌는게 있다! 바로 `bitCount` 메서드!

```java
Integer.bitCount(num)
//num의 숫자를 binary로 변환한 후, 1의 수를 반환한다.
```

이걸 활용하면

```java
public int nextBigNumber(int n)
{
  int cnt = Integer.bitCount(n);
  while(Integer.bitCount(++n) != cnt) {}
  return n;
}
```

위처럼 세줄 컷 가능ㅎ 혼모노들 많다…쒸익...



## 15. 프린터

모르겠어서 풀이 찾아봤다. 우선순위 큐나 linked list를 활용하는 방법이 있는 것 같은데 일단 linked list도 공부할 겸 한번 도전!

```java
import java.util.Arrays;
import java.util.LinkedList;

class Print {
    int priority;
    int idx;
    
    public Print(int priority, int idx) {
        this.priority = priority;
        this.idx = idx;
    }
}

class Solution {
    public int solution(int[] priorities, int location) {
		LinkedList<Print> list = new LinkedList<>();
		
		for(int i=0; i<priorities.length; i++) {
			list.add(new Print(priorities[i],i));
		}
		
		Arrays.sort(priorities);
		int max = priorities[priorities.length-1];
		System.out.println(Arrays.toString(priorities));
		int cnt = 1;
		while(list.size()>1) {
			Print now = list.remove();
			if(now.priority<max) {
				list.add(now);
			} else {
				if(now.idx==location) {
					return cnt;
				}
				cnt++;				
				max = priorities[priorities.length-cnt];			
			}
		}
		
	    return priorities.length; //위에서 리턴 안되면 마지막에 출력되는거임
    }
}
```

ㅋㅋㅋㅋㅋ결국 풀었다ㅋㅋㅋㅋㅋㅋ **개행복** 근데 많이 헤맸다.
Print 클래스를 생성해 priority와 Idx를 기록해주고, Priority를 정렬해 우선순위를 추적, list에서 탐색중인 값이 Priority보다 작으면 삭제 후 맨 뒤로 보내주는 과정을 반복했다.
만약 탐색 중인 값이 Priority 와 같으면 (보다 클 일은 없으므로) 걔를 출력해주고 cnt값을 늘린 후

**LinkedList 메서드**

```java
LinkedList<Integer> list = new LinkedList<>();
list.add(특정 객체를 맨 뒤에 add);
list.add(index,특정 객체); //특정 객체를 특정 위치에 add
list.addFirst(특정 객체를 맨 앞에 add);
list.remove(); //맨 마지막 객체 삭제
list.removeFirst(); //맨 처음 객체 삭제
list.remove(index); //특정 위치의 객체 삭제
list.contains(특정 객체); //list가 특정 객체를 포함하는지 안하는지 boolean으로 리턴
```



## 16. 카펫

```java
class Solution {
    public int[] solution(int brown, int red) {
		int[] answer = new int[2];
		int a = 0;
		int b = 0;
		for(int i=0; i<=Math.sqrt(red); i++) {
			if(((brown/2)-2-i)*(i)==red) {
				b = i;
				a = (brown/2)-2-b;
				break;
			}
		}
		answer[0] = a+2;
		answer[1] = b+2;
	    return answer;
    }
}
```

그림 그려보고, 가로랑 세로 길이의 방정식 2개 알아내서 풀었다!


## 17. 위장

모르겠음. 풀이 찾아보자

```java
import java.util.HashMap;

class Solution {
    public int solution(String[][] clothes) {
        int answer = 1;
    	HashMap<String,Integer> hm = new HashMap<String,Integer>();
    	for(int i=0; i<clothes.length; i++) {
    		if(hm.containsKey(clothes[i][1])) {
    			hm.replace(clothes[i][1], hm.get(clothes[i][1])+1);
    		} else {
    			hm.put(clothes[i][1], 1);
    		}
    	}
    	
    	for(int num : hm.values()) {
    		answer *= num+1;
    	}
    	
    	answer -= 1;
        return answer;
    }
}
```

조합을 너무 어렵게 생각했던 것 같다. 3C2든 5C1이든, 해당 종류를 구하고

다시 한번, 문제를 푸는데 알아야 하는 변수가 무엇인지, 그리고 어떤 변수들이 서로 연결되어 있어야 하는지! 어떤 메서드를 활용해야 편하니까 어떤 자료구조로 해당 변수들을 가져와야 하는지 먼저 곰곰이 생각해보고 문제를 풀면 좋을 것 같다.



## 18. 다리를 건너는 트럭

```java
import java.util.LinkedList;
import java.util.Queue;


public class Car {
    int weight;
    int location;
    
    public Car(int weight, int location){
        this.weight = weight;
        this.location = location;
    }
}

class Solution {
    public int solution(int bridge_length, int weight, int[] truck_weights) {
        //다리 위에 있는 차들의 목록
        LinkedList<Car> bridge = new LinkedList<>();
        //기다리고 있는 차들의 목록
        Queue<Car> waiting = new LinkedList<Car>();
        
        int cur_time = 0;
        int cur_weight = 0;
        
        for(int i=0; i<truck_weights.length; i++){
            waiting.offer(new Car(truck_weights[i],0));
        }
        
        //기다리는 차가 없을 때까지
        while(!waiting.isEmpty()){
            cur_time++;
            //새로운 차가 들어올 수 있을 때
            System.out.println("1. "+waiting.peek().weight+" 이 대기중입니다. ");
            
            if(cur_weight+waiting.peek().weight<=weight){
                System.out.println(waiting.peek().weight+" 이 추가되었습니다.");
                bridge.add(waiting.poll());
                cur_weight += bridge.getLast().weight;
                for(Car cars : bridge){
                   cars.location++;
                }
            //새로운 차가 들어올 수 없을 때    
            } else{
                System.out.println("새로운 차가 들어올 수 없어 한 칸씩 움직입니다. 현재 선두는 "+bridge.getFirst().weight);
                for(Car cars : bridge){
                    cars.location++;
                }
            }
            
            if(bridge.getFirst().location==bridge_length) {
                System.out.println(bridge.getFirst().weight+"가 도착하여 나갑니다");
                cur_weight -= bridge.getFirst().weight;
                bridge.removeFirst();
            }
        }
        
        //마지막 차는 while문에서 빠져나오기 때문에 마지막 차가 건너는 시간을 추가해줘야 한다
        cur_time += bridge_length;
        System.out.println(cur_time);
        return cur_time;
    }
}
```

for문이 필요한가, while문이 필요한가?
언제 반복문이 종료되어야 하는가? (종료 조건은 무엇인가)

꼼꼼하게 잘 생각해보는게 중요하다.

## 19. 주식 가격

```java
import java.util.Arrays;
import java.util.ArrayList;

class Solution {
    public int[] solution(int[] prices) {
        ArrayList<Integer> ans = new ArrayList<Integer>(); 
        for(int i=0; i<prices.length; i++){
            int cnt = 0;
            for(int j=i+1; j<prices.length; j++){
                cnt++;
                if(prices[i]>prices[j]){
                    ans.add(cnt);
                    break;
                }
                if(j==prices.length-1){
                ans.add(cnt);
                }
            }
            // System.out.println("1. "+i+"는 "+cnt+"초 동안 가격이 떨어지지 않았습니다");
        }
        ans.add(0);
        
        int[] answer = new int[ans.size()];
        for(int i=0; i<answer.length; i++){
            answer[i] = ans.get(i).intValue();
        }
        // System.out.println(Arrays.toString(answer));
        return answer;
    }
}
```

프로그래머스에서도 곳곳에 주석으로 프린트해가면서 하면 충분히 할 수 있어! 쫄지 말자.