following 4 lines has to be commented on 702, related to WDYN exceptions:

```abap    
       ls_obj_old-wdyc-excp  = is_controller-controller_exceptions.
       ls_obj_old-wdyc-excpt = is_controller-controller_exception_texts.
```

and

```abap
        controller_exceptions        = rs_controller-controller_exceptions
        controller_exception_texts   = rs_controller-controller_exception_texts
```
and
```abap
      SORT <ls_meta>-controller_exceptions.
      SORT <ls_meta>-controller_exception_texts.
```