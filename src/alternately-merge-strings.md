You are given two strings `word1` and `word2`. Merge the strings by adding letters in alternating order, starting with `word1`. If a string is longer than the other, append the additional letters onto the end of the merged string.

==Return _the merged string._==

 C solution(not working)
```c
#include <stdio.h>
#include <string.h> // For strlen()
#include <stdlib.h> // For malloc()
// char * word1,* word2;
char * mergeAlternately(char * word1, char * word2){
    int len1=strlen(word1);
    int len2=strlen(word2);
    char *result=malloc(len1+len2+1);

    int k =0;
    int i=0;
    // for(int i=0;word1[i] || word2[i];i++){
    //     if(word1[i]) result[k++] = word1[i]; 
    //     if(word2[i]) result[k++] = word2[i]; 
    // }
    while(i<len1 || i < len2)
    {
        if(i<len1) result[k++] = word1[i]; 
        if(i<len2) result[k++] = word2[i];
        i++;
    }
result[k] = '\0';
return result;
}

```

## Python Solution 
(also known as SLIDING WINDOW approach)
```python
class Solution(object):
    def mergeAlternately(self, word1, word2):
        """
        :type word1: str
        :type word2: str
        :rtype: str
        """
        result = ""
        for i in range(max(len(word1),len(word2))):
            if i < len(word1):
                result+=word1[i]
            if i < len(word2):
                result+=word2[i]
        return result   

```