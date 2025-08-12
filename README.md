#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Hello World";
    int len = strlen(str);

    printf("Reversed string: ");
    for (int i = len - 1; i >= 0; i--) {
        printf("%c", str[i]);
    }
    printf("\n");

    return 0;
}
OUTPUT
Reversed string: dlroW olleH
string = "Hello World"

# Method 1: Using slicing
reversed_string = string[::-1]
print("Reversed string:", reversed_string)

# Method 2: Manual loop
rev = ""
for ch in string:
    rev = ch + rev
print("Reversed string (manual):", rev)
OUTPUT
Reversed string: dlroW olleH
Reversed string (manual): dlroW olleH
# Reverse-a-string
