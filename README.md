#include <stdio.h>
int main() {
    int a, b, c;
      printf(“25331A05D6\n”);
    printf("enter three numbers:\n");
    scanf("%d %d %d", &a, &b, &c);
    if(a>b && a>c){
     printf("a is max %d", a);
    }
    else{
     if(b>c) {
         printf("b is max %d", b);
    }else{
        printf("c is max %d", c);
    }
    }return 0;
}
