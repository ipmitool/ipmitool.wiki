Coding standards used in IPMItool
==================

* documentation - at least a bit of documentation is required
* indentation - only tabulator is allowed for indentation
* line width is 80 chars
* one tabulator is 8 chars, however this isn't zealously pursued
* absolutely no trailing white spaces - no exceptions
* absolutely no trailing tabulators
* code readability shouldn't be sacrificed over line width
* there is no space between function name and parenthesis

        :::C
        memset (&data, 0, sizeof(data)); /* <- NO! */
        memcpy(&dst, &src, sizeof (src)); /* <- NO! */

* functions

        :::C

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

* if block

        :::C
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


* switch block

        :::C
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

* switch block - **DO NOT** - if you ever find yourself in need of the following, then you're doing something wrong. Simply - don't and put "some code here" into function.

        :::C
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

* comments

        :::C
        /* Unacceptable ways to comment the code */

        if (ptr == NULL) { /* don't put comment here */
          return (-1);
        }

        /*****************
         * This is comment
         *****************/

        /* Unacceptable way of writing
           multi-line comment
         */

         // C++ comment - use only C-style comments!


        /* Preferred ways to comment the code */
        if (ptr == NULL) {
          /* put comment here */
          return (-1);
        }

        /* multi-line
         * comment
         */

        /* in-line comment */
        uint8_t *ptr = NULL; /* not preferred, but mostly ok */

* pointers - the following applies to all situations in code!

        :::C
        uint8_t * data; /* WRONG */
        uint8_t *data; /* CORRECT */

* cast - don't put space between parenthesis and variable name

        :::C
        i = (int)j;

* malloc() - return value must be checked, always!
* assert() - don't; really, why would you?
* free() - pointer to memory that has been just freed must be set to NULL immediately!
* atoi(), atol() - don't use these, use str2\*() from 'lib/helper.c' - no exceptions!
* strto\*() - use str2*(). As str2\*() aren't perfect, and if you really need to use strto\*() functions, then 'errno' and, if applicable, end_ptr must be checked
* print outs, error messages etc.

        :::C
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
        "This is OK...");
          lprintf(LOG_NOTICE,
        "to get alignment and check length of print-outs.");
        }


        int
        main()
        {
          /* Some code */
          if (rsp == NULL) {
            lprintf(LOG_ERR,
        "But it isn't ok in this situation.");
            return (-1);
          }
          return 0;
        }

* standardized types from _stdint.h_ should be used over generic C types. This is mandatory for structures!
* declaration of variables

        :::C
        /* Please, avoid doing this! */
        int i = 0, validread = 1, thresh_available = 1;

* "pretty formatting" code - despite it looks pretty, it's rather annoying when code has to be changed. Therefore don't.

        :::C
        /* DO NOT */
        int foo    = 1;
        int foobar = 2;
        int i      = 3;