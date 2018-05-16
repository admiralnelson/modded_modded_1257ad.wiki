# Typical script
normal script (procedure, in M&B script)
```
("your_script_name",
[
 #param goes here
	(store_script_param, ":varname", 1)
	(try_begin), 
		#operations here
	(try_begin), 
])
```
normal script (procedure, pseudocode)
```
procedure your_script_name(varname)
begin
	//procedure here
end
```

# Example script procedure
in M&B script
```
("modded2x_print_fizzbuzz",
    [
        (store_script_param, ":input_size", 1),
        (try_for_range, ":i", 1, ":input_size"),
            (store_mod, reg0, ":i", 3),
            (store_mod, reg1, ":i", 5),
            (str_clear, s1),
            (try_begin),
                (eq, reg0,0),
                    (str_store_string, s1, "@{s1}Fizz"),
            (try_end),
            (try_begin),
                (eq, reg1,0),
                    (str_store_string, s1, "@{s1}Buzz"),
            (try_end),
            (try_begin),
                (neq, reg0,0),(neq, reg1,0),
                    (assign, reg0, ":i"),
                    (str_store_string, s1, "@{reg0}"),
            (try_end),
            (display_message, s1),
        (try_end),     
    ])
```
in pseudocode:
```
procedure modded2x_print_fizzbuzz(input_size)
begin
	for(i <- 0 to input_size) do
		REG0 <- i mod 3
		REG1 <- i mod 5
		S0 <- ""
		if(REG0 = 0) then
			S1 <- S1 + "Fizz"
		if(REG1 = 0) then
			S1 <- S1 + "Buzz"
		if(REG0 <> 0) and (REG1 <> 0) then
			REG0 <- i
			S1 <- REG0
		Output(S1)
end
```