HTML5 in GM is a troublesome thing. Your game does not have to run in html5, but it shouldn't make html5 compiles fail entirely. 

## Shaders
### Do declare vars in for init
Do not:
```
float i;
for(i = 0.0
```

Do:
```
for(float i = 0.0
```

### Do not use non-constant expressions in loops 
Do not: 
```
for(float i = uniform_dynamic_var; i < uniform_dynamic_var2; i++)
```

Do:
```
for(float i = 0.0f; i < 100; i++){
    if(i >= uinform_dynamic_var_2){
      break;
    }
}