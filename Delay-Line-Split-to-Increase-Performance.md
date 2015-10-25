
awka-0.7.5 生成的c代码主体逻辑如下：

``` c
while (awka_getline(a_TEMP, awka_dol0(0), awka_gets(a_bivar[a_FILENAME]), FALSE, TRUE)->dval > 0 && awka_setNF())
{
  if (awka_vartrue(awka_match(a_TEMP, FALSE, awka_dol0(0), _litr0_awka, NULL)))    
  {
    // ... actions ...
    awka_varcpy(awka_arraysearch1(data_awk, _lits15_awka, a_ARR_CREATE, 1), awka_doln(3, 0));
  }

  nextrec:;
}
```

其中的一个问题是`awka_setNF()`会对每一行都进行split动作。而这实际上不是对每一行都必须的，并因此对性能产生了负面影响。 

我们只需要在使用变量`NF`或者`$n`之前进行字符串分隔操作就可以了。其对应的函数分别为`awka_NFget()`和`awka_doln()`。

经实践检验，性能提升明显。