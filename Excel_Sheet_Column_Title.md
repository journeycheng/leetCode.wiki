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

## **JAVA**

