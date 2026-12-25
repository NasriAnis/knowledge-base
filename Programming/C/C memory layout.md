![](../../Files/Attachments/Pasted%20image%2020261218142628.png)

```c
#include <stdio.h>

// Global variables (stored in initialized data segment)
int globalVar = 10;
char message[] = "Hello";

// Global uninitialized variables (stored in BSS segment)
int globalVarBss;
char messageBss[50];

int main()
{
    // Static variable (also stored in initialized data segment)
    static int staticVar = 20;
    printf("Global variable: %d\n", globalVar);
    printf("Static variable: %d\n", staticVar);
    printf("Message: %s\n", message);
    
    // Static uninitialized variable (also stored in BSS)
    static int staticVarBss;
    // Assigning values at runtime
    globalVarBss = 10;
    staticVarBss = 20;
    snprintf(messageBss, sizeof(messageBss), "Hello BSS");
	
	// Stored in the stack
    int local_var = 10;  
	
    return 0;
}
```

using the `size` command we can look at the sizes of the different sections.
