Awka-ELM 可以用来给AWK提供扩展函数。

基本上，awka在生成C代码时，按以下优先级顺序确定要生成的C调用接口。

1. core builtin function
2. user defined function in awk program
3. extended builtin function
4. user defined function

对于用户自定义的扩展函数，函数接口如下

``` c
#include <libawka.h> 

a_VAR * 
mymath_fn( a_VARARG *va )
{ 
  a_VAR *ret = NULL;

  if (va->used < 2)
    awka_error("function mymath expecting 2 arguments, only got %d.\n",va->used);

  ret = awka_getdoublevar(FALSE);
  ret->dval = awka_getd(va->var[0]) + awka_getd(va->var[1]) + 
                  (va->var[0]->dval * va->var[1]->dval);

  return ret;
}
```

其中相关结构体的定义如下：

``` c
typedef struct {
  double dval;          /* the variable's numeric value */
  char * ptr;           /* pointer to string, array or RE structure */
  unsigned int slen;    /* length of string ptr as per strlen */
  unsigned int allc;    /* space mallocated for string ptr */
  char type;            /* records current cast of variable */
  char type2;           /* special flag for dual-type variables */
  char temp;            /* TRUE if a temporary variable */
} a_VAR;

typedef struct {
  a_VAR *var[256];
  int used;
} a_VARARG;
```

编译
----

``` sh
% gcc -c mymath.c

% awka -i mymath.h 'BEGIN { print mymath(3,4) }' > test.c

% gcc -I. test.c mymath.o -lawka -lm -o mytest

% mytest
```


