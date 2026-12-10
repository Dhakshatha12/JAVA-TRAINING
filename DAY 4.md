&#x20;

class Prg1

{

public static void main(String args\[])// Step 1

{ 

Scanner sc=new Scanner(System.in);

System.out.print("Enter No : " );

int no=sc.nextInt();



for(int i=1;i<=no;i++) // outer for

{

&#x09;for(int j=1;j<=i;j++) // inner for 

&#x09;{

&#x09;System.out.print(i + " ");

&#x20;       \\} // j++ 

&#x09;System.out.println();

} // i++

}

}





\-------------------------------------------------------------------











//HOLLOW PATTERN



ENTER NO: 7



\* \* \* \* \* \* \* 

\*           \*

\*           \*

\*           \*

\*           \*

\*           \*

\* \* \* \* \* \* \*    



**import java.util.\*;**

**class Main**

**{**

**public static void main(String args\[])// Step 1**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**



**for(int i=1;i<=no;i++) // outer for**

**{**

&#x09;**for(int j=1;j<=no;j++) // inner for** 

&#x09;**{**

&#x09;**if(i==1||j==1||i==no||j==no)**

&#x09;**System.out.print("\*");**

&#x20;      **else**

&#x09;**System.out.print(" ");**

&#x20; **System.out.print(" ");**

&#x20;       **} // j++** 

&#x09;**System.out.println();**

**} // i++**

**}**

**}**     

**--------------------------------------------------------------------------------**

Enter No : 6

\*           

&#x20; \*         

&#x20;   \*       

&#x20;     \*     

&#x20;       \*   

&#x20;         \* 

**import java.util.\*;**

**class Main**

**{**

**public static void main(String args\[])// Step 1**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**



**for(int i=1;i<=no;i++) // outer for**

**{**

&#x09;**for(int j=1;j<=no;j++) // inner for** 

&#x09;**{**

&#x09;**if(i==j)**

&#x09;**System.out.print("\*");**

&#x20;      **else**

&#x09;**System.out.print(" ");**

&#x20; **System.out.print(" ");**

&#x20;       **} // j++** 

&#x09;**System.out.println();**

**} // i++**

**}**

**}**     

**--------------------------------------------------------------------------------**

Enter No : 7

\*           \* 

&#x20; \*       \*   

&#x20;   \*   \*     

&#x20;     \*       

&#x20;   \*   \*     

&#x20; \*       \*   

\*           \* 



**import java.util.\*;**

**class Main**

**{**

**public static void main(String args\[])// Step 1**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**



**for(int i=1;i<=no;i++) // outer for**

**{**

&#x09;**for(int j=1;j<=no;j++) // inner for** 

&#x09;**{**

&#x09;**if(i==j|| (i+j)==no+1)**

&#x09;**System.out.print("\*");**

&#x20;      **else**

&#x09;**System.out.print(" ");**

&#x20; **System.out.print(" ");**

&#x20;       **} // j++** 

&#x09;**System.out.println();**

**} // i++**

**}**

**}**     

**-------------------------------------------------**

**C,D,E,F,H,I,J,K,L,M,N,W,P,Q,R,S,T,U,V,X,Y,Z**

**--------------------------------------------------------**

Enter No : 6

A 

A A 

A A A 

A A A A 

A A A A A 

A A A A A A 



**import java.util.\*;** 

**class Main**

**{**

**public static void main(String args\[])// Step 1**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**



**for(int i=1;i<=no;i++) // outer for**

**{**

&#x20; **int a=65;//--------------for this code**

&#x09;**for(int j=1;j<=i;j++) // inner for** 

&#x09;**{**

&#x09;**System.out.print((char)a + " ");//----------for this code**

&#x20;       **} // j++** 

&#x09;**System.out.println();**

**} // i++**

**}**

**}**

**--------------------------------------------------------------------------**

Enter No : 5

A 

A B 

A B C 

A B C D 

A B C D E 



**import java.util.\*;** 

**class Main**

**{**

**public static void main(String args\[])// Step 1**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**



**for(int i=1;i<=no;i++) // outer for**

**{**

&#x20; **int a=65;**

&#x09;**for(int j=1;j<=i;j++) // inner for** 

&#x09;**{**

&#x09;**System.out.print((char)a + " ");**

&#x20;        **a++;//----------------------------for this code**

&#x20;       **} // j++** 

&#x09;**System.out.println();**

**} // i++**

**}**

**}**

**-------------------------------------------------------------------------------**

Enter No : 5

A 

B C 

D E F 

G H I J 

K L M N O 

**import java.util.\*;** 

**class Main**

**{**

**public static void main(String args\[])// Step 1**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**

**int a=65;//--------------------------------------for this**

**for(int i=1;i<=no;i++) // outer for**

**{**



&#x09;**for(int j=1;j<=i;j++) // inner for** 

&#x09;**{**

&#x09;**System.out.print((char)a++ + " ");**

&#x20;       **} // j++** 

&#x09;**System.out.println();**

**} // i++**

**}**

**}**

**-----------------------------------------------------------------**

Enter No : 5

A 

B B 

C C C 

D D D D 

E E E E E 



**import java.util.\*;** 

**class Main**

**{**

**public static void main(String args\[])// Step 1**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**

**int a=65;**

**for(int i=1;i<=no;i++) // outer for**

**{**



&#x09;**for(int j=1;j<=i;j++) // inner for** 

&#x09;**{**

&#x09;**System.out.print((char)a+ " ");**

&#x20;       **} // j++** 

&#x20;       **a++;//---------------------------------for this**

&#x09;**System.out.println();**

**} // i++**

**}**

**}**

**------------------------------------------------------------------------------------------------------**

&#x09;**PASCAL TRIANGLE** 

**>notes**

Enter No : 5

1 

1 1 

1 2 1 

1 3 3 1 

1 4 6 4 1 



**import java.util.\*;** 

**class Main**

**{**

**public static void main(String args\[])// Step 1**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**

**int c=1;//-----for this code**

**for(int i=0;i<no;i++) // outer for**

**{**

&#x09;**for(int j=0;j<=i;j++) // inner for** 

&#x09;**{**

&#x20;   **if(j==0){**

&#x20;     **c=1;**

&#x20;   **}**

&#x20;   **else{**

&#x20;     **c=c\*(i-j+1)/j;//--formula**

&#x20;   **}**

&#x09;**System.out.print(c + " ");**

&#x20;       **} // j++** 

&#x09;**System.out.println();**

**} // i++**

**}**

**}**

**-------------------------------------------------------------------------------**

**ARRAY :**



**// EXAMPLE OF SINGLE DIMENSIONAL ARRAY** 



import java.util.\*; 

class Main

{

public static void main(String args\[])

{ 

Scanner sc=new Scanner(System.in);

System.out.print("Enter No : " );

int no=sc.nextInt();

int arr\[] = new int\[no];

for(int i=0;i<no;i++)

{

&#x09;System.out.print("ENTER ELEMENT IN " +i+ ":");

&#x20; arr\[i]=sc.nextInt();

} // i++

for(int i=0;i<no;i++){

&#x20; System.out.print(arr\[i]+ " ");

}



}

}

OUTPUT:

**Enter No : 3**

**ENTER ELEMENT IN 0:1**

**ENTER ELEMENT IN 1:4**

**ENTER ELEMENT IN 2:3**

**1 4 3** 

**--------------------------------------------------------------------------------**

**//2 - DIMENSIONAL ARRAY**



**import java.util.\*;** 

**class Main**

**{**

**public static void main(String args\[])**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**

**int a=1;**

**int arr\[]\[] = new int\[no]\[no];**

**for(int i=0;i<no;i++)**

**{**

&#x20; **for(int j=0;j<no;j++){**

&#x20;   **arr\[i]\[j]=a++;**

&#x20; 

&#x09;**System.out.print(arr\[i]\[j]+ " ");**

&#x20; 

**}** 

**System.out.println(" ");**



**}**

**}**

**}**



OUTPUT:

Enter No : 10

1 2 3 4 5 6 7 8 9 10  

11 12 13 14 15 16 17 18 19 20  

21 22 23 24 25 26 27 28 29 30  

31 32 33 34 35 36 37 38 39 40  

41 42 43 44 45 46 47 48 49 50  

51 52 53 54 55 56 57 58 59 60  

61 62 63 64 65 66 67 68 69 70  

71 72 73 74 75 76 77 78 79 80  

81 82 83 84 85 86 87 88 89 90  

91 92 93 94 95 96 97 98 99 100  

\--------------------------------------------------------------------------------------

// 3 - DIMENSIONAL ARRAY MATRIX



**import java.util.\*;** 

**class Main**

**{**

**public static void main(String args\[])**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**

**int a=1;**

**int arr\[]\[]\[] = new int\[no]\[no]\[no];**

**for(int m=0;m<no;m++)**

**{**

&#x20; **System.out.println("Matrix :" +m);**



&#x20; **for(int i=0;i<no;i++){**



&#x20; **for(int j=0;j<no;j++){**



&#x20;   **arr\[m]\[i]\[j]=a++;**

&#x20; 

&#x09;**System.out.print(arr\[m]\[i]\[j]+ " ");**

&#x20; **}**

&#x20; **System.out.println( );**

**}** 

**System.out.println("\\n");**



**}**

**}**

**}**

OUTPUT:

Enter No : 3

Matrix :0

1 2 3 

4 5 6 

7 8 9 





Matrix :1

10 11 12 

13 14 15 

16 17 18 





Matrix :2

19 20 21 

22 23 24 

25 26 27 

\-----------------------------------------------------------------------------------------

// ADDITION MATRIX



Bimport java.util.\*; 

class Main

{

public static void main(String args\[])

{ 

Scanner sc=new Scanner(System.in);

System.out.print("Enter No : " );

int no=sc.nextInt();

int a=1;

int arr1\[]\[]\[] = new int\[no]\[no]\[no];

int arr2\[]\[]\[] = new int\[no]\[no]\[no];

int arr3\[]\[]\[] = new int\[no]\[no]\[no];

for(int m=0;m<no;m++)

{

&#x20; System.out.println("Matrix :" +m);



&#x20; for(int i=0;i<no;i++){



&#x20; for(int j=0;j<no;j++){



&#x20;   arr1\[m]\[i]\[j]=a;

&#x20;   arr2\[m]\[i]\[j]=arr1\[m]\[i]\[j];

&#x20;   arr3\[m]\[i]\[j]=arr2\[m]\[i]\[j]+arr1\[m]\[i]\[j];



&#x20; 

&#x09;System.out.print(arr3\[m]\[i]\[j]+ " ");

&#x20; a=a+10;

&#x20; }

&#x20; System.out.println( );

} 

System.out.println("\\n");



}

}

}

**OUTPUT:**

**Enter No : 2**

**Matrix :0**

**202 222** 

**242 262** 





**Matrix :1**

**282 302** 

**322 342** 

**-------------------------------------------------------------------------------------------------**



**import java.util.\*;** 

**class Main**

**{**

**public static void main(String args\[])**

**{** 

**Scanner sc=new Scanner(System.in);**

**System.out.print("Enter No : " );**

**int no=sc.nextInt();**

**int a;**

**int arr\[]\[] = new int\[no]\[];**

**for(int i=0;i<no;i++)**

**{**

&#x20; **System.out.print("Enter Col " + i + " size:");**

&#x20; **arr\[i]=new int\[sc.nextInt()];//to create col size**

**}**

&#x20; **for(int i=0;i<no;i++){**

&#x20;    **a=101;**

&#x20;     **for(int j=0;j<arr\[i].length;j++){**

&#x20;        **arr\[i]\[j]=a++;**

&#x20;        	**System.out.print(arr\[i]\[j]+ " ");**

&#x20;     **}**

&#x20;     **System.out.println();**

**}** 

&#x20;   **System.out.println("\\n");**

**}**

**}**

OUTPUT:

Enter No : 3

Enter Col 0 size:5

Enter Col 1 size:9

Enter Col 2 size:1

101 102 103 104 105 

101 102 103 104 105 106 107 108 109 

101 

\---------------------------------------------------------------------------

**JAGGED ARRAY** 





import java.util.\*; 

class Main

{

public static void main(String args\[])

{ 

int d1\[]={101,102,103,104,105,106,107,108,109,110};

int d2\[]={101,102,103,104,105};

int d3\[]={101,102,103};

int twodim\[]\[] ={d1,d2,d3};

for(int i=0;i<twodim.length;i++)

{

&#x20; for(int j=0;j<twodim\[i].length;j++){

&#x20;   System.out.print(twodim\[i]\[j]+ " ");

&#x20; }

&#x20;    System.out.println();

&#x20;     }

&#x20;     

} 

&#x20;

}

**OUTPUT:**

**101 102 103 104 105 106 107 108 109 110** 

**101 102 103 104 105** 

**101 102 103** 

**--------------------------------------------------------------------------------------**

**// JAVA PROGRAM FOR ARRAY SORTING LOGIC** 



import java.util.Scanner;

import java.util.Arrays;

class Main

{

public static void main(String args\[])

{ 

int d1\[]={7,1,3,2,0,6};

Arrays.sort(d1);



for(int i:d1)//enhanced for loop{

System.out.println(i+ " ");

}}

// enhancedfor loop specially for arrays and objects 

// no need ri initialize , condition checking , inc/Deprecated

//if you pass an array into a variable , it can take element one bye one 



**OUTPUT:**

**0** 

**1** 

**2** 

**3** 

**6** 

**7** 

**---------------------------------------------------------------------------------**



**//**LC - 88. MERGE SORTED ARRAY





**class Solution {**

&#x20;   **public void merge(int\[] nums1, int m, int\[] nums2, int n ){**

&#x20;       **for(int i = 0 ; i<n;i++){**

&#x20;           **nums1\[m+i]= nums2\[i];**

&#x20;       **}**

&#x20;       **Arrays.sort(nums1);**

&#x20;   **}**

**}**



output:



Example 1:



Input: nums1 = \[1,2,3,0,0,0], m = 3, nums2 = \[2,5,6], n = 3

Output: \[1,2,2,3,5,6]

Explanation: The arrays we are merging are \[1,2,3] and \[2,5,6].

The result of the merge is \[1,2,2,3,5,6] with the underlined elements coming from nums1.

\-----------------------------------------------------------------------------------------------



//LC - 867. Transpose Matrix



**class Solution {**

&#x20;   **public int\[]\[] transpose(int\[]\[] matrix) {**

&#x20;       **int r= matrix.length;**

&#x20;       **int c = matrix\[0].length;**

&#x20;       **int \[]\[] arr= new int \[c]\[r];**

&#x20;       **for(int i =0;i<r;i++){**

&#x20;           **for(int j =0;j<c;j++){**

&#x20;               **arr\[j]\[i]=matrix\[i]\[j];**

&#x20;           **}**

&#x20;       **}**

&#x20;       **return arr;**

&#x20;   **}**

**}**



OUTPUT:



Example 1:



Input: matrix = \[\[1,2,3],\[4,5,6],\[7,8,9]]

Output: \[\[1,4,7],\[2,5,8],\[3,6,9]]

\---------------------------------------------------------------------

//LC - 1572. Matrix Diagonal Sum



**class Solution {**

&#x20;   **public int diagonalSum(int\[]\[] mat) {**

&#x20;       **int n =mat.length;**

&#x20;       **int sum=0;**

&#x20;       **for (int i =0 ;i<n;i++){**

&#x20;           **sum=sum+mat\[i]\[i];//primary sum**

&#x20;           **sum=sum+mat\[i]\[n-1-i];//secondary sum**

&#x20;       **}**

&#x20;       **if(n%2==1){**

&#x20;           **sum=sum-mat\[n/2]\[n/2];//for not repeating the mid value twice**

&#x20;       **}**

&#x20;       **return sum;**

&#x20;   **}**

**}**



***output:***

Example 2:



Input: mat = \[\[1,1,1,1],

&#x20;             \[1,1,1,1],

&#x20;             \[1,1,1,1],

&#x20;             \[1,1,1,1]]

Output: 8





\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&\&

**// 1572 - Matrix Diagonal Sum - Logic explanation**

**class Main {**

**public static void main(String args\[])**

**{**

&#x20;    **int\[]\[] mat={{1,2,3},{4,5,6},{7,8,9}};**

&#x20;       **int n=mat.length;**

&#x20;       **int sum=0;**

&#x20;       **for(int i=0;i<n;i++)**

&#x20;       **{**

&#x20;           **sum=sum+mat\[i]\[i]; // Primary sum**

&#x20;           **System.out.println("Primary sum : row - " + i + " col - " + i + " and  sum = " + sum);**

&#x20;           **sum=sum+mat\[i]\[n-1-i]; // Secondary sum**



&#x20;           **System.out.println("secondary sum : row - " + i + " col - " + (n-1-i) + " and  sum = " + sum);**

&#x20;       **}**

&#x20;       **if(n%2==1)**

&#x20;       **{**

&#x20;        **System.out.println("Matrix Mid value :" + mat\[n/2]\[n/2]);**

&#x20;          **sum=sum-mat\[n/2]\[n/2];**

**}**

&#x20;       **System.out.println("Sum without duplicate : "+ sum);**

&#x20;   **}**

**}**





##### output:

Primary sum : row - 0 col - 0 and  sum = 1

secondary sum : row - 0 col - 2 and  sum = 4

Primary sum : row - 1 col - 1 and  sum = 9

secondary sum : row - 1 col - 1 and  sum = 14

Primary sum : row - 2 col - 2 and  sum = 23

secondary sum : row - 2 col - 0 and  sum = 30

Matrix Mid value :5

Sum without duplicate : 25



\------------------------------------------------------------------------------------------

//LC - 73. Set Matrix Zeroes





class Solution {

&#x20;   public void setZeroes(int\[]\[] matrix) {

&#x20;         int r =matrix.length;

&#x20;         int c =matrix\[0].length;

&#x20;           int\[]\[] arr = new int \[r]\[c];

&#x20;           

&#x20;       for(int i=0;i<r;i++){

&#x20;           

&#x20;       for(int j=0;j<c;j++){

&#x20;           arr\[i]\[j] =matrix\[i]\[j];

&#x20;       }

&#x20;       }

&#x20;       for(int i=0;i<r;i++){

&#x20;           for(int j=0;j<c;j++){

&#x20;               if(arr\[i]\[j]==0){

&#x20;                   for(int k=0;k<c;k++)

&#x20;                   matrix\[i]\[k]=0;

&#x20;                  for(int k=0;k<r;k++)

&#x20;                   matrix\[k]\[j]=0;

&#x20;               }

&#x20;           }

&#x20;       }

&#x20;   }

}



OUTPUT:

Example 2:





Input: matrix = \[\[0,1,2,0],\[3,4,5,2],\[1,3,1,5]]

Output: \[\[0,0,0,0],\[0,4,5,0],\[0,3,1,0]]

\---------------------------------------------------------------------

&#x20;





































