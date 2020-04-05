* Put docstrings for all functions
* Add fizzbuzz sample
Replace:
```
if (has_parameter_string)
    {
        stored_parameter = set_parameter_value(
            parameter_value, parameter_type, parameter_string);
    }
    else
    {
        parameter_value->literal = NULL;
    }
```

With:
```
stored_parameter = set_parameter_value(
            parameter_value, parameter_type, 
            parameter_string);
```

...which can handle NULL and zero-size parameter strings.