# Question:
   Given a positive integer, return its corresponding column title as appear in an Excel sheet.

   For example:
                
                1 -> A

                2 -> B

                ...

                26 -> Z

                27 -> AA

         


------


# Solutions:

## **C:**
```
char *convertToTitle(int n) {
    char *s;    //创建字符指针
    int fac = 26, char_size = 0, num = n, i = 1;
    while(num > 0)   //判断字符个数
    {
        num = (num - 1)/fac;
        char_size++;
    }
    
    s = (char*)malloc(char_size*sizeof(char));   //分配内存

    while(n>0){   //从末位开始确定字符
        n--;
        *(s+char_size-i) = (char)(n%fac + 'A') + *s;   
        n/=fac;
        i++;
    }
    return s;
}
```

------

## **JAVA**
方法一：
```
public class Solution {
    public String convertToTitle(int n) {
        String result="";
        String map = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
        n--;
        while(!(n<0))
        {
            result = map.charAt(n%26) + result;
            n = n/26 -1;
        }
        return result;
    }
}
```
方法二：
```
public class Solution {
public static String convertToTitle(int n) {
  int fac=26;String s="";
    while(n>0){
        n--;
        s=(char)(n%26+'A')+s;
        n/=fac;
    }
    return s;
} 
```

------

## **Python**

```
class Solution:
    # @param n, an integer
    # @return a string
    def convertToTitle(s, n):
        s = ''
        while(n):
            s = chr(((n-1)%26) + ord('A')) + s
            n = (n - 1)/26
        return s
```
