/// **BRANCHING IF** 





import java.util.\*;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;     Scanner sc = new Scanner(System.in);

&#x20;     int no = sc.nextInt();



&#x20;     if(no <= 9)

&#x20;      System.out.println("SINGLE DIGIT");  



&#x20;      else if(no > 9 \&\& no <= 99 )

&#x20;      System.out.println("DOUBLE DIGIT");  





&#x20;      else{

&#x20;       System.out.println("INVALID");

&#x20;      }

&#x20;   }

}

\---------------------------------------------------------------------------------------------------------------



**Ascii** - American standard code for information interchange (https://cdn.shopify.com/s/files/1/1014/5789/files/Extended-ASCII-Table\_large.jpg?14948660931384897703)

Total ascii code - 256 

0 = null

1 to 31 - non printable characters( alt, shift, ctrl,arrows, capslock, numslock...)

32 - spacebar

65 to 90 - capital letter

127 and above - Extended Ascii 

> USE OF ASCII = alphabets to one numeric value 



// **PROGRAM FOR ASCII FINDING**



import java.util.\*;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       System.out.println("Enter a character:");

&#x20;       char c = sc.next().charAt(0);



&#x20;       int a = c;



&#x20;       System.out.println(c + " - ASCII is : " + a);



&#x20;       sc.close();

&#x20;   }

}

OUTPUT

Enter a character:

W

W - ASCII is : 87

\----------------------------------------------------------------------------------------------------------------

//**Character Classification Program using ASCII Values**





import java.util.\*;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       System.out.println("Enter a character:");

&#x20;       char c = sc.next().charAt(0);



&#x20;       int a = c;

&#x20;        

&#x20;         if(a>=65 \&\& a<=90){

&#x20;           System.out.println("CAPITAL LETTER ");

&#x20;         }else if (a>=97 \&\& a<=122){

&#x20;           System.out.println("SMALL LETTER");

&#x20;         }else if( a >=48 \&\& a<=57){

&#x20;           System.out.println("NUMBER");

&#x20;         }

&#x20;         else{

&#x20;           System.out.println("SPECIAL CHARACTER ");

&#x20;         }

&#x20;       sc.close();

&#x20;   }



}



OUTPUT

Enter a character:

D

CAPITAL LETTER 

\---------------------------------------------------------------------------------------------------------------------------------------------------

**// FINDING IF A CHAR IS VOWEL USING SWITCH CASE**

import java.util.\*;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       System.out.println("Enter a character:");

&#x20;       char ch = sc.next().charAt(0);



&#x20;       switch(ch)

&#x20;       {

&#x20;         case 'a' :

&#x20;         case 'e' :

&#x20;         case 'i' :

&#x20;         case 'o' :

&#x20;         case 'u' :

&#x20;         case 'A' :

&#x20;         case 'E' :

&#x20;         case 'I' :

&#x20;         case 'O' :

&#x20;         case 'U' :



&#x20;         System.out.println(ch + " IS VOWEL ");

&#x20;         break;



&#x20;         default:

&#x20;         System.out.println(ch + " IS NOT A VOWEL");

&#x20;         break;

&#x20;       }

&#x20;           

&#x20;         }

&#x20;      

&#x20;   }

OUTPUT;

Enter a character:

A

A IS VOWEL 

\------------------------------------------------------------------------------------------------------------------------

// **MONTH USING SWITCH CASE**



import java.util.\*;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       System.out.println("Enter a MONTH:");

&#x20;       String ch = sc.next();

&#x20;       

&#x20;       switch(ch.toLowerCase())

&#x20;       {

&#x20;         case "december", "january" , "february" :

&#x20;         System.out.println("WINTER");

&#x20;         case "march" , "april" , "may" , "june":

&#x20;         System.out.println("SUMMER");

&#x20;         case "july", "august", "september":

&#x20;         System.out.println("MONSOON");

&#x20;         case "october" , "november":

&#x20;         System.out.println("POST MONSOON / AUTUMN");



&#x20;         break;



&#x20;         default:

&#x20;         System.out.println( " DEFAULT");

&#x20;         break;

&#x20;       }

&#x20;           

&#x20;         }

&#x20;      

&#x20;   }

**OUTPUT**

Enter a MONTH:

june

SUMMER

MONSOON

POST MONSOON / AUTUMN

\---------------------------------------------------------------------------------------------------------------------------------------------

// 	**CONDITIONAL / TERNARY STATEMENT Eg PROGRAM:**





import java.util.\*;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       System.out.println("Enter a :");

&#x20;       int a = sc.nextInt();

&#x20;       System.out.println("Enter b :");

&#x20;       int b = sc.nextInt();

&#x20;       

&#x20;       String ans = a > b ? "a is big": "b is big";

&#x20;       System.out.println("ANSWER : " + ans);

&#x20;         }

&#x20;       

&#x20;      

&#x20;   }

**OUTPUT**:

Enter a :

2

Enter b :

3

ANSWER : b is big

\-----------------------------------------------------------------------------------------------------------------------------------------------

**Ex: Find the biggest number from 3 variables using ternary operators**

**CONSTRAINTS: Should use \&\& , the main logic statement should be in single line** 





import java.util.\*;



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       System.out.println("Enter a :");

&#x20;       int a = sc.nextInt();

&#x20;       System.out.println("Enter b :");

&#x20;       int b = sc.nextInt();

&#x20;       System.out.println("Enter c :");

&#x20;       int c = sc.nextInt();

&#x20;       

&#x20;       

&#x20;       System.out.println(a > b ?a>c? "a is big": "c is big":b>c?"b is big":"c is big");



&#x20;         }

&#x20;       

&#x20;      

&#x20;   }

**output:**

Enter a :

6

Enter b :

7

Enter c :

8

c is big

\--------------------------------------------------------------------------------------------------------------------------

**// LC - 2119. A Number After a Double Reversal**



class Solution {

&#x20;   public boolean isSameAfterReversals(int num) {

&#x20;     return num == 0 || ( num%10) !=0;

&#x20;    }

}



Example 1:



Input: num = 526

Output: true

Explanation: Reverse num to get 625, then reverse 625 to get 526, which equals num.

\----------------------------------------------------------------------------------------------------------------------------

**//**LC -2413. Smallest Even Multiple



**class Solution {**

&#x20;   **public int smallestEvenMultiple(int n) {**

&#x20;     **return n%2 ==0 ? n : 2\*n ;**

&#x20;   **}**

**}**



**Example 1:**



Input: n = 5

Output: 10

Explanation: The smallest multiple of both 5 and 2 is 10.

\-------------------------------------------------------------------------------------------------------------------------------

**IF**-- CHECKS CONDITION WHICH IS A FORM OF TRUE OR FALSE 

**SWITCH**-- CHOOSES THE OPTIONS 

WE CAN USE **DEFAULT** ANYWHERE IN THE SWITCH LIKE THAT WE CANNOT USE THE **ELSE** BEFORE IF 

\-------------------------------------------------------------------------------------------------------------------------------------



// for loop program 



**import java.util.\*;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;     **System.out.print("ENTER NO:");**

&#x20;     **int no = sc.nextInt();**

&#x20;     **for(int i=1; i<=no; i++)**

&#x20;     **System.out.print(i+",");**

&#x20;   **}**

**}**



output:

**ENTER NO:7**

**1,2,3,4,5,6,7,**

**-------------------------------------------------------------------------------------------------------------------------------------------**

&#x09;TEST CASE:

INPUT: 

ENTER NO:5

ENTER TABLE:3



OUTPUT:

1\*3=3

2\*3=6

3\*3=9

4\*3=12

5\*3=15



**import java.util.\*;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;     **System.out.print("ENTER NO:");**

&#x20;     **int no = sc.nextInt();**

&#x20;     **System.out.print("ENTER TABLE :");**

&#x20;     **int t = sc.nextInt();**

&#x20;     **for(int i=1; i<=no; i++)**

&#x20;     **System.out.println(i + "\*"+ t +"=" + (i\*t));**

&#x20;   **}**

**}**



&#x20;     **System.out.println(i + "\*"+ t +"=" + (i\*t));**

&#x20;   **}**

**}**



**output:**

**ENTER NO:5**

**ENTER TABLE :5**

**1\*5=5**

**2\*5=10**

**3\*5=15**

**4\*5=20**

**5\*5=25**

\------------------------------------------------------------------------------------------------------------------------------------------

// FACTORIAL IN FOR LOOP 

**import java.util.\*;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;     **System.out.print("ENTER NO:");**

&#x20;     **int no = sc.nextInt();**

&#x20;     **int fact = 1;**

&#x20;     **for(int i=1; i<=no; i++){**

&#x20;       **fact\*=i;**

&#x20;     **}**

&#x20;     **System.out.println("FACTORIAL VALUE:" +fact);**

&#x20;   **}**

**}**

**OUTPUT:**

**ENTER NO:2**

**FACTORIAL VALUE:2**

**-----------------------------------------------------------------------------------------------------------------------------------------**

//FIBONACCI SERIES



**import java.util.\*;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;     **System.out.print("ENTER NO:");**

&#x20;     **int no = sc.nextInt();**

&#x20;     **int f1 = 1 , f2 = 0, f3 = 1;**

&#x20;     **for(int i=1; i<=no; i++){**

&#x20;       **f3 = f1+f2;**

&#x20;       **f1 = f2;**

&#x20;       **f2 = f3;**

&#x20;      **System.out.print( f3 + " ");**

&#x20;     **}**



&#x20;   **}**

**}**

**OUTPUT:**

**ENTER NO:7**

**1 1 2 3 5 8 13**  

\--------------------------------------------------------------------------------------------------

// LC - 509. Fibonacci Number



**class Solution {**

&#x20;   **public int fib(int n) {**

&#x20;       **if (n<=1) return 0;**

&#x20;       **int f1 = 1 , f2 = 0, f3 = 1;**

&#x20;     **for(int i=1; i<=n; i++){**

&#x20;       **f3 = f1+f2;**

&#x20;       **f1 = f2;**

&#x20;       **f2 = f3;**

&#x20;     **}**

&#x20;      **return f3;**

&#x20;   

&#x20;   **}**

**}**

**OUTPUT:**

**F(0) = 0, F(1) = 1**

**F(n) = F(n - 1) + F(n - 2), for n > 1.**



**Example 1:**



**Input: n = 2**

**Output: 1**

**Explanation: F(2) = F(1) + F(0) = 1 + 0 = 1.**

**-------------------------------------------------------------------------------------------**

//ARMSTRONG NUMBER

&#x20;EXAMPLE:

**import java.util.\*;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;     **System.out.print("ENTER NO:");**

&#x20;     **int no = sc.nextInt();**

&#x20;     **int sum = 0,a,m;**

&#x20;     **m=no;**

&#x20;     **while(no>= 1)**

&#x20;       **{**

&#x20;         **a=no %10;**

&#x20;         **sum = sum+(a\*a\*a);**

&#x20;         **no=no/10;**

&#x20;       **}**

&#x20;     **if(sum==m)**

&#x20;      **System.out.print( "ARMSTRONG NUMBER ");**

&#x20;     **else**

&#x20;      **System.out.print( " NOT ARMSTRONG NUMBER ");**

&#x20;     **}**



&#x20;   **}**

**OUTPUT:**

**ENTER NO:153**

**ARMSTRONG NUMBER** 

**--------------------------------------------------------------------------------------------------------------------------------**

**import java.util.\*;**



**public class Main {**

&#x20;   **public static void main(String\[] args) {**

&#x20;     **Scanner sc = new Scanner(System.in);**

&#x20;     **int max = Integer.MAX\_VALUE;//wrapper** 

&#x20;     **int min = Integer.MIN\_VALUE;**

&#x20;     

&#x20;      **System.out.println( "Range upper limit: " +max);**

&#x20;      **System.out.println( "Range lower limit: " +min);**

&#x20;    

&#x20;     **}**



&#x20;   **}**



output:



Range upper limit: 2147483647

Range lower limit: -2147483648

\----------------------------------------------------------------------------------------------------------------------------------

//LC - 7. Reverse Integer



**class Solution {**

&#x20;   **public int reverse(int x) {**

&#x20;     **int rev=0;**

&#x20;     **while(x!=0){**

&#x20;       **int digit=x%10;**

&#x20;       **x=x/10;**

&#x20;     

&#x20;     **if(rev>Integer.MAX\_VALUE/10|| rev ==Integer.MAX\_VALUE \&\& digit>7)**

&#x20;     **return 0;**

&#x20;      **if(rev<Integer.MIN\_VALUE/10|| rev ==Integer.MIN\_VALUE \&\& digit<-8)**

&#x20;     **return 0;**

&#x20;     **rev=rev\*10+digit;**

&#x20;   **}**

&#x20;   **return rev;**

**}**

**}**

OUTPUT:

Example 1:



Input: x = 123

Output: 321

\-------------------------------------------------------------------------------------------------------------------------------------

//LC - 9. Palindrome Number





**class Solution {**

&#x20;   **public boolean isPalindrome(int x) {**

&#x20;    **if(x<0 || (x%10==0 \&\& x!= 0))**

&#x20;     **return false;**

&#x20;     **int rev=0;**

&#x20;     **while(x>rev)**

&#x20;     **{**

&#x20;       **rev = rev\*10+x%10;**

&#x20;       **x=x/10;**

&#x20;     **}**

&#x20;     **return x==rev || x==rev/10;**



&#x20;   **}**

**}**

Example 1:



Input: x = 121

Output: true

Explanation: 121 reads as 121 from left to right and from right to left.

\-----------------------------------------------------------------------------------------------------------
// HOMEWORK

// LC - 1979. Find Greatest Common Divisor of Array

class Solution {
    public int findGCD(int[] nums) {
   int min = nums[0];
        int max = nums[0];

        // Find minimum and maximum
        for (int num : nums) {
            min = Math.min(min, num);
            max = Math.max(max, num);
        }

        // Find GCD using Euclidean Algorithm
        while (max % min != 0) {
            int rem = max % min;
            max = min;
            min = rem;
        }

        return min;
    }
}

Example 1:

Input: nums = [2,5,6,9,10]
Output: 2
Explanation:
The smallest number in nums is 2.
The largest number in nums is 10.
The greatest common divisor of 2 and 10 is 2.
------------------------------------------------------------------------------------------------------------------------------------------------
 // HOMEWORK

LC - 202 HAPPY NUMBER 

import java.util.HashSet;

class Solution {
    public boolean isHappy(int n) {
        HashSet<Integer> set = new HashSet<>();

        while (n != 1) {
            if (set.contains(n)) {
                return false;
            }

            set.add(n);

            int sum = 0;

            while (n > 0) {
                int digit = n % 10;
                sum += digit * digit;
                n /= 10;
            }

            n = sum;
        }

        return true;
    }
}
--------------------------------------------------------------------------------------------------------------------------------














































































