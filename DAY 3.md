*https://meet.google.com/ixh-ddzh-wfz*



**// LC - 1523. Count Odd Numbers in an Interval Range**



**class Solution {**

&#x20;   **public int countOdds(int low, int high) {**

&#x20;     **return (high +1)/2 - low/2;**

&#x20;   **}**

**}**

**------------------------------------------------------------------**

**//** ARMSTRONG NUMBER



**import java.util.Scanner;**



**class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **for(int i=10;i<=10000;i++)**

&#x20;     **{**

&#x20;       **int temp=i,dig=0,sum = 0;//multiple declaration**

&#x20;       **for(int j=temp;j>0;j=j/10)**

&#x20;       **{dig++;}**

&#x20;        **temp=i;**

&#x20;       **//ARMSTRONG NUMBER**

&#x20;       **for(int k=temp;k>0;k=k/10)**

&#x20;       **{**

&#x20;         **int digit=k%10;**

&#x20;         **int pow=1;**



&#x20;         **for(int m=1;m<=dig;m++)**

&#x20;         **{pow=pow\*digit;}**

&#x20;         **sum=sum+pow;**

&#x20;       **}**

&#x20;       **if(sum==i)**

&#x20;        **System.out.println(i+" ");**

&#x20;     **}**

&#x20;   **}**

**}**

**------------------------------------------------------------------**

**>JAVA AND PYTHON SUPPORTS UNICODE CHARACTERS**

**>UNICODE CHARACTERS SUPPORTS ALL HUMAN LANGUAGES INCLUDING ascii**

**>MORE THAN 65533 UNICODE CHARACTERS.**



&#x20;UNICODE CHARACTERS: **https://www.ssec.wisc.edu/\~tomw/java/unicode.html#x0B80**

**----------------------------------------------------------------------**

\*\*//\*\*PYTHON CODE TO PRINT UNICODE CHARACTERS



**for i in range(2944,3072):**

&#x20;**print(chr(i),end= '')**



OUTPUT:

//TAMIL UNICODE WILL BE PRINTED\\\\

**--------------------------------------------------------------------------**

EMOJI CHARACTER LIST URL\*\*: https://unicode.org/emoji/charts/full-emoji-list.html\*\*



**//** JAVA CODE TO PRINT EMOJI UNICODE CHARACTERS



**import java.util.Scanner;**

**class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;       **System.out.println("\\uD83D\\uDE00");**

&#x20;   **}**

**}**

&#x20; OUTPUT:

&#x20;   **😀**

**-----------------------------------------------------------------------------------**

LC - 258. Add Digits

**class Solution {**

&#x20;   **public int addDigits(int num) {**

&#x20;      **while(num>=10)**

&#x20;      **{**

&#x20;         **int sum = 0 ;**

&#x20;         **while(num>0)**

&#x20;         **{**

&#x20;           **sum =sum+num%10;**

&#x20;           **num/=10;**

&#x20;         **}**

&#x20;         **num=sum;**

&#x20;      **}**

&#x20;      **return num;**

&#x20;   **}**

**}**

OUTPUT:

Example 1:



Input: num = 38

Output: 2

Explanation: The process is

38 --> 3 + 8 --> 11

11 --> 1 + 1 --> 2

Since 2 has only one digit, return it.

\--------------------------------------------------------------------------------------------

LC - 50. Pow(x, n)



**import java.util.Scanner;**



**class Solution{**

&#x20;     **public double myPow(double x, int n){**

&#x20;       **long exp=n;**

&#x20;       **if(exp<0){**

&#x20;         **x=1/x;**

&#x20;         **exp=-exp;**

&#x20;       **}**

&#x20;       **double res=1;**

&#x20;       **while(exp>0){**

&#x20;         **if(exp%2==1)**

&#x20;         **{res=res\*x;}**

&#x20;         **x\*=x;**

&#x20;         **exp=exp/2;**

&#x20;       **}**

&#x20;       **return res;**

&#x20;     **}**

**}**

**class Main**

**{**

&#x20; **public static void main(String args\[])**

&#x20; **{**

&#x20;   **Solution s=new Solution();**

&#x20;   **double res=s.myPow(2.10000,3);**

&#x20;   **System.out.println(res);**

&#x20;   **res=s.myPow(2.00000,-2);**

&#x20;   **System.out.println(res);**



&#x20; **}**

**}5**

**-------------------------------------------------------------------------**

LC - 1342.Number of Steps to Reduce a Number to Zero



**class Solution {**

&#x20;   **public int numberOfSteps(int num) {**

&#x20;     **int cnt=0;**

&#x20;     **for(;num>0;cnt++)**

&#x20;     **{**

&#x20;       **if(num%2==0)**

&#x20;        **num=num/2;**

&#x20;       **else**

&#x20;        **num=num-1;**

&#x20;     **}**

&#x20;     **return cnt;**

&#x20;   **}**

**}**





**Example 1:**



**Input: num = 14**

**Output: 6**

**Explanation:**

**Step 1) 14 is even; divide by 2 and obtain 7.**

**Step 2) 7 is odd; subtract 1 and obtain 6.**

**Step 3) 6 is even; divide by 2 and obtain 3.**

**Step 4) 3 is odd; subtract 1 and obtain 2.**

**Step 5) 2 is even; divide by 2 and obtain 1.**

**Step 6) 1 is odd; subtract 1 and obtain 0.**

\--------------------------------------------------------------------------

LC - 367. Valid Perfect Square



**class Solution {**

&#x20;   **public boolean isPerfectSquare(int num) {**

&#x20;      **for(int i =1;i<=num/i;i++){**

&#x20;       **if(i\*i==num)**

&#x20;       **return true;**

&#x20;      **}**

&#x20;      **return false;**

&#x20;   **}**

**}**



Example 1:



Input: num = 16

Output: true

Explanation: We return true because 4 \* 4 = 16 and 4 is an integer.

\--------------------------------------------------------------------------------

LC - 172. Factorial Trailing Zeroes



**class Solution {**

&#x20;   **public int trailingZeroes(int n) {**

&#x20;     **int cnt=0;**

&#x20;     **for(int i =5;i<=n;i=i\*5){**

&#x20;       **cnt=cnt+n/i;**

&#x20;     **}**

&#x20;     **return cnt;**

&#x20;   **}**

**}**

&#x20;



**Example 1:**



**Input: n = 3**

**Output: 0**

**Explanation: 3! = 6, no trailing zero.**

**------------------------------------------------------------------------------------**

&#x20;LC - 2520. Count the Digits That Divide a Number

**class Solution {**

&#x20;   **public int countDigits(int num) {**

&#x20;       **int cnt = 0;**

&#x20;       **for(int t = num;t>0;t=t/10)**

&#x20;       **{**

&#x20;           **int dig=t%10;**

&#x20;           **if(num%dig==0)**

&#x20;           **cnt++;**

&#x20;       **}**

&#x20;       **return cnt;**

&#x20;   **}**

**}**



**Example 1:**



**Input: num = 7**

**Output: 1**

**Explanation: 7 divides itself, hence the answer is 1.**

**--------------------------------------------------------------------------------**

**// Example of call by value**



**class Swap**

**{**

**void method(int a,int b) // Parameterized method(method creation or implementation or definition)**

**{**

**int temp=a;**

**a=b;**

**b=temp;**

**}**

**}**

**class Main1**

**{**

**public static void main(String args\[]) // Entry point**

**{**

**Swap s=new Swap();**

**int a=10;**

**int b=5;**

**s.method(a,b);//method calling - a,b are called as arguments**

**System.out.println("a is : " + a);**

**System.out.println("b is : " + b);**

**}**

**}**

**-----------------------------------------------------------------------------------**

**import java.util.Scanner;**

**// Example of call by reference**



**class Swap**

**{**

**void method(int a,int b) {**

**int temp=a;**

**a=b;**

**b=temp;**

**}**

**}**

**class Main**

**{**

**public static void main(String args\[]) // Entry point**

**{**

**Swap s=new Swap();**

**int a=10;**

**int b=5;**

**s.method();**

**System.out.println("a is : " + s.a);**

**System.out.println("b is : " + s.b);**

**}**

**}**

**-----------------------------------------------------------------------------**

SIGNATURE DEFINE A METHOD

returntype methodname(parameters)

{



}

while calling should not use return type

methodname(arguments)

\-------------------------------------------------------------------------------

**Patterns**

Types of pattern programs



1.Star pattern

2.Number

3.Alphabet

4.Pyramid

5.Hollow

\----------------------------------------------------------------

**RULES**



**1.HOW MANY ROWS NEEDED?**

**2.HOW MANY COLUMNS NEEDED?**

**3.WHAT TO PRINT IN A CELL?**

**(CELL IS A COMBINATION OF ROWS AND COLUMNS)**

**---------------------------------------------------------------**

**// PATTERN**



**import java.util.Scanner;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;      **System.out.println("ENTER NO: ");**

&#x20;     **int no = sc.nextInt();**

&#x20;     **for(int i =1;i<=no;i++){**

&#x20;       **for(int j =1;j<=i;j++){**

&#x20;         **System.out.print(j+ " ");**

&#x20;

&#x20;     **}**

&#x20;     **System.out.println();**

&#x20;   **}**

**}**

**}**



OUTPUT:

ENTER NO:

7

1

1 2

1 2 3

1 2 3 4

1 2 3 4 5

1 2 3 4 5 6

1 2 3 4 5 6 7

\-------------------------------------------------------------------------------------

**import java.util.Scanner;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;      **System.out.println("ENTER NO: ");**

&#x20;     **int no = sc.nextInt();**

&#x20;     **for(int i =1;i<=no;i++){**

&#x20;       **for(int j =1;j<=i;j++){**

&#x20;         **System.out.print(i+ " ");**

&#x20;

&#x20;     **}**

&#x20;     **System.out.println();**

&#x20;   **}**

**}**

**}**

OUTPUT:

ENTER NO:

7

1

2 2

3 3 3

4 4 4 4

5 5 5 5 5

6 6 6 6 6 6

7 7 7 7 7 7 7

**-----------------------------------------------------------------------**

**import java.util.Scanner;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;      **System.out.println("ENTER NO: ");**

&#x20;     **int no = sc.nextInt();**

&#x20;     **for(int i =1;i<=no;i++){**

&#x20;       **for(int j =1;j<=i;j++){**

&#x20;         **System.out.print("\*");/\* prints**

&#x20;

&#x20;     **}**

&#x20;     **System.out.println();**

&#x20;   **}**

**}**

**}**

output:

ENTER NO:

7

\*

\*\*

\*\*\*

\*\*\*\*

\*\*\*\*\*

\*\*\*\*\*\*

\*\*\*\*\*\*\*

\---------------------------------------------------------------------------------------------------

**HOMEWORK:**

**>263- UGLY NUM**

**>1952- THREE DIVISORS**

**--------------------------------------------------------**

**EXERCISE:**



**Enter no:5**



**1**

**2 3**

**4 5 6**

**7 8 9 10**

**11 12 13 14 15**



import java.util.Scanner;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;     Scanner sc = new Scanner(System.in);

&#x20;      System.out.println("ENTER NO: ");

&#x20;     int no = sc.nextInt();

&#x20;     int a=1;// contiuous num

&#x20;     for(int i =1;i<=no;i++){

&#x20;       for(int j =1;j<=i;j++){

&#x20;         System.out.print(a++ +" ");// a++

&#x20;

&#x20;     }

&#x20;     System.out.println();

&#x20;   }

}

}

\-------------------------------------------------------------------

**ENTER NO:**

**5**

&#x20;    **1**

&#x20;   **2 2**

&#x20;  **3 3 3**

&#x20; **4 4 4 4**

&#x20;**5 5 5 5 5**



import java.util.Scanner;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;     Scanner sc = new Scanner(System.in);

&#x20;      System.out.println("ENTER NO: ");

&#x20;     int no = sc.nextInt();

&#x20;

&#x20;     for(int i =1;i<=no;i++){

&#x20;         for(int s=i;s<=no;s++){// for pyramid

&#x20;       System.out.print(" ");

&#x20;         }

&#x20;       for(int j =1;j<=i;j++){

&#x20;         System.out.print(i +" ");

&#x20;

&#x20;     }

&#x20;     System.out.println();

&#x20;   }

}

}

\----------------------------------------------------------------

**ENTER NO:**

**5**

&#x20;    **1**

&#x20;   **1 2**

&#x20;  **1 2 3**

&#x20; **1 2 3 4**

&#x20;**1 2 3 4 5**

&#x20;**1 2 3 4 5**

&#x20; **1 2 3 4**

&#x20;  **1 2 3**

&#x20;   **1 2**

&#x20;    **1**



import java.util.Scanner;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;     Scanner sc = new Scanner(System.in);

&#x20;      System.out.println("ENTER NO: ");

&#x20;     int no = sc.nextInt();

&#x20;

&#x20;     for(int i =1;i<=no;i++){

&#x20;         for(int s=i;s<=no;s++){

&#x20;       System.out.print(" ");

&#x20;         }

&#x20;       for(int j =1;j<=i;j++){

&#x20;         System.out.print(j +" ");

&#x20;

&#x20;     }

&#x20;     System.out.println();

&#x20;   }





&#x20;     for(int i =no;i>=1;i--){

&#x20;         for(int s=i;s<=no;s++){

&#x20;       System.out.print(" ");

&#x20;         }

&#x20;       for(int j =1;j<=i;j++){

&#x20;         System.out.print(j+" ");

&#x20;

&#x20;     }

&#x20;     System.out.println();

&#x20;   }

&#x20;   }

}

\-----------------------------------------------------------------------

**ENTER NO:**

**6**

**1**

**1 2**

**1 2 3**

**1 2 3 4**

**1 2 3 4 5**

**1 2 3 4 5 6**

**1 2 3 4 5 6**

**1 2 3 4 5**

**1 2 3 4**

**1 2 3**

**1 2**

**1**



import java.util.Scanner;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;     Scanner sc = new Scanner(System.in);

&#x20;      System.out.println("ENTER NO: ");

&#x20;     int no = sc.nextInt();

&#x20;

&#x20;     for(int i =1;i<=no;i++){

&#x20;         //for(int s=i;s<=no;s++){

&#x20;       //System.out.print(" ");

&#x20;

&#x20;       for(int j =1;j<=i;j++){

&#x20;         System.out.print(j +" ");

&#x20;

&#x20;     }

&#x20;     System.out.println();

&#x20;   }





&#x20;     for(int i =no;i>=1;i--){

&#x20;        // for(int s=i;s<=no;s++){

&#x20;       //System.out.print(" ");

&#x20;

&#x20;       for(int j =1;j<=i;j++){

&#x20;         System.out.print(j+" ");

&#x20;

&#x20;     }

&#x20;     System.out.println();

&#x20;   }

&#x20;   }

}

\------------------------------------------------------------------

HOMEWORK:



1. LC - 263.UGLY NUMBER


**class Solution {**

&#x20;   **public boolean isUgly(int n) {**

&#x20;       **if (n <= 0) {**

&#x20;           **return false;**

&#x20;       **}**



&#x20;       **while (n % 2 == 0) {**

&#x20;           **n /= 2;**

&#x20;       **}**



&#x20;       **while (n % 3 == 0) {**     

&#x20;     **n /= 3;**

&#x20;      **}**



&#x20;       **while (n % 5 == 0) {
            n /= 5;**

&#x20;      **}**



&#x20;       **return n == 1;**

&#x20;   **}**

**}**

**-----------------------------------------------------------------------**

2.HOMEWORK

1952\. LC - Three Divisors





**class Solution {**

&#x20;   **public boolean isThree(int n) {**

&#x20;       **int sqrt = (int) Math.sqrt(n);**



&#x20;       **// Check if n is a perfect square**

&#x20;       **if (sqrt \* sqrt != n) {**

&#x20;           **return false;**

&#x20;       **}**



&#x20;       **// Check if sqrt is prime**

&#x20;       **for (int i = 2; i \* i <= sqrt; i++) {**

&#x20;           **if (sqrt % i == 0) {**

&#x20;               **return false;**

&#x20;           **}**

&#x20;       **}**



&#x20;       **return sqrt > 1;**

&#x20;   **}**

**}**





