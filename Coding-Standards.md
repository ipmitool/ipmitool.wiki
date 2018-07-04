Coding standards used in IPMItool
==================

* Documentation - at least a bit of documentation is required.
  Don't comment obvious things (e.g. do not repeat the code in English),
  but do explain the general idea of your code, the purpose of your variables,
  and the units they hold. Use descriptive names for your functions and variables.

  This is bad:
  ```c
  int t;
  ```

  And this is good:
  ```c
  int timeout_ms; /* Time to wait (in ms) for the <action> to finish */
  ```
* Function and variable naming
  * Be descriptive:

    ```c
    /* BAD */
    int a;
    int myvar1;
    int super;
    char *ptr;

    /* GOOD */
    int ipmi_error_counter;
    char *ipmi_response_buffer;
    ```
    
  * Case style.

    Please always use `snake_case` and never ever use `CamelCase`.

    ```c
    int IPMIvariableForSomePurpose; /* REALLY bad! */
    int ipmi_variable_for_some_purpose; /* GOOD */
    ```

  * Naming OEM functions and variables.
    Use `oem_<oemname>_<entity_name>` scheme. Therefore:

    ```c
    /* BAD */
    int ipmi_my_super_variable;
    int my_super_variable;
    int ipmi_mycompany_descriptive_variable_name;

    /* GOOD */
    int oem_mycompany_descriptive_variable_name;
    int oem_acme_get_platform_id(struct ipmi_intf *);
    ```

* Indentation and alignment - only tabulator is allowed for indentation, and spaces should
  be used for alignment within the same indentation level. Here the `--->` symbol
  represents a tabulator, in further examples this symbol is not used, but tabulators
  are still implied for indents:
  ```c
  void
  function(int arg)
  {
  --->int variable1 = initializer(param1, param2, param3,
  --->                            param4, param5); /* Indent to the same level,
  --->                                                then align with spaces */

  --->if (short_condition) { /* Short conditions, the curly is on the same line */
  --->--->expression;
  --->}
  ...
  --->{
  ...
  --->--->if (SOMETHING > arg &&       /* Multi-line conditions must */
  --->--->    SOMETHING_OTHER < arg && /* be aligned inside their */ 
  --->--->    COMPLETELY_OFF != arg)   /* operator's indent level */
  --->--->{ /* For multi-line conditions, the opening curly must
  --->--->     be aligned to `if` on a new line */
  --->--->--->do_something(); /* Inner code is always 1 tab deeper */
  --->--->}
  ...
  --->}
  ...
  }
  ```
  This technique makes it irrelevant what size of tabstop is used, the code will always look properly;
* Try to stick to line width of 80 chars considering tab size of 8 characters.
  If your code is too deeply indented and doesn't fit, it's a sign that it needs refactoring.
  Some exceptions, if justified, may be accepted though;
* Code readability shouldn't be sacrificed over line width;
* Absolutely no trailing white spaces or tabulators - no exceptions
* There is no space between function name and parenthesis
  ```c
  memset (&data, 0, sizeof(data)); /* <- NO! */
  memcpy(&dst, &src, sizeof (src)); /* <- NO! */
  ```
* Functions

  ```c
  struct ipmi_rs *
  get_some_stuff()
  {
  /* some code here */
  }

  int
  main()
  {
          printf("Hello world!\n");
          return 0;
  }

* Conditional `if` block

  ```c
  if (ptr == NULL) {
          /* do stuff */
  } else if (ptr !== NULL) {
          /* do something else */
  } else {
          /* just in case */
  }
        
  /* This style of if-block is not preferred/discouraged */
  if (i == 0)
          printf("Hello world!\n");

  printf("Nice to meet you.");
  ```
* Conditional `switch` block

  ```c
  /* Both styles are accepted, although the latter 
   * consumes more indentation, therefore isn't suitable 
   * everywhere.
   */
  switch (typecode) {
          case 0:
                  /* comment */
                  i = 0;
                  break;
          case 1:
                  i = 1;
                  break;
  }

  switch (typecode) {
  case 0:
          /* comment */
          i = 0;
          break;
  case 1:
          i = 1;
          break;
  }

  /* Please, DON'T ... */
  switch (foo) {
  case 1: case 2: case 3:
          do_something();
  }
  ```

* Conditional `switch` block - **DO NOT** - if you ever find yourself in need of the following,
  then you're doing something wrong. Simply - don't and put "some code here" into a function.

  ```c
  switch (foo) {
  case 1:
          {
                  /* some code here */
          }
          break;
  case 2:
          {
                  /* some code here */
          }
          break;
          /* ... */
  }
  ```

* Comments

  **Unacceptable ways to comment the code**
  ```c

  if (ptr == NULL) { /* don't put comment here */
          return (-1);
  }

  /*****************
   * Don't draw frames!
   *****************/

  /* Unacceptable way of writing
     multi-line comments
   */

  // C++ comment - use only C-style comments!
  ```

  **Preferred ways to comment the code**
  ```c
  if (ptr == NULL) {
          /* put comment here */
          return (-1);
  }

  /* multi-line
   * comment
   */

  uint8_t *ptr = NULL; /* in-line comments are not encouraged, but mostly ok */
  ```

* Pointers - the following applies to all situations in code!

  ```c
  uint8_t * data; /* WRONG: No free-floating asterisks */
  uint8_t *data; /* CORRECT: Asterisk sticks to the variable name */
  ```

* Casts - don't put space between parenthesis and variable name

  ```c
  i = (int) j; /* WRONG */
  i = (int)j; /* CORRECT */
  ```

* `malloc()` - return value must be checked, always!
* `assert()` - don't; really, why would you?
* `free()` - pointer to memory that has been just freed must be set to NULL immediately!
   The only exception is when a variable is freed right before leaving its visibility scope.
   That is like this:
   ```
   {
           void *ptr;
           /* Allocation of ptr happens here */
           free(ptr); /* free() is right before the end of visibility of ptr */
   }
   ```
   or this:
   ```
   int
   function(void)
   {
           void *ptr; /* IMPORTANT: ptr is not static */
           /* Allocation of ptr happens here */
           if (error_condition) {
                   /* free() is right before return from a function
                      where ptr is defined */
                   free(ptr);
                   return -1;
           }
   }   
   ```
   In all other cases `free(ptr);` must be immediately followed by `ptr = NULL;`
* `atoi()`, `atol()` - don't use these, use `str2*()` from `lib/helper.c` - no exceptions!
* `strto*()` - use `str2*()`. As `str2*()` aren't perfect, and if you really need to
  use `strto*()` functions, then `errno` and, if applicable, `end_ptr` must be checked.
* Print outs, error messages etc.

  ```c
  /* STDOUT */
  printf("Hello world!\n");

  /* STDERR - error messages. Note, there is no "\n". */
  lprintf(LOG_ERR, "Printer is on fire!");

  /* Notice worthy message - warning. */
  lprintf(LOG_NOTICE, "Don't forget to check cooker!");
        
  void
  printf_help()
  {
          lprintf(LOG_NOTICE,
  "This is OK in a function's top level...");
          lprintf(LOG_NOTICE,
  "to get alignment and check length of multi-line print-outs.");
  }

  int
  main()
  {
          /* Some code */
          if (rsp == NULL) {
                  lprintf(LOG_ERR,
  "But it isn't ok on a nested level or for single-line prints.");
                  return (-1);
          }
          return 0;
  }

* Standardized types from _stdint.h_ should be used over generic C types.
  This is mandatory for structures!
* declaration of variables

  ```c
  /* Please, avoid multiple variables declaration with a single type specifier! */
  int i = 0, validread = 1, thresh_available = 1;
  ```

* "pretty formatting" code - despite it looks pretty, it's rather annoying when code has to be changed.
  Therefore don't.

  ```c
  /* DO NOT */
  int foo    = 1;
  int foobar = 2;
  int i      = 3;
  ```

  The only exception is multi-dimension array or array of structures initialization where the maximum
  length of all fields except for the last one is known. But better don't even in this case:

  ```c
  struct some_struct {
          uint8_t a;
          uint16_t b;
          unsigned char *s;
  };

  struct some_struct[SOME_COUNT] = {
          { 1,   65535, "Some string here" },
          /* ... */
          { 255,   325, "Some very long string here" },
  }
  ```
