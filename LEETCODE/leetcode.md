# Решения задач на leetcode (python/c++)

## Содержание
* [1. Two Sum](#1-two-sum)
* [2. Add Two Numbers ](#2-add-two-numbers)
* [9. Palindrome Number](#9-palindrome-number)
* [13. Roman to Integer](#13-roman-to-integer)
* [14. Longest Common Prefix](#14-longest-common-prefix)
* [20. Valid Parentheses](#20-valid-parentheses)
* [21. Merge Two Sorted Lists](#21-merge-two-sorted-lists)
* [26. Remove Duplicates from Sorted Array](#26-remove-duplicates-from-sorted-array)
* [27. Remove Element](#27-remove-element)
* [28. Find the Index of the First Occurrence in a String](#28-find-the-index-of-the-first-occurrence-in-a-string)
* [35. Search Insert Position](#35-search-insert-position)
* [36. Valid Sudoku](#36-valid-sudoku)
* [49. Group Anagrams](#49-group-anagrams)
* [58. Length of Last Word](#58-length-of-last-word)
* [66. Plus One](#66-plus-one)
* [67. Add Binary](#67-add-binary)
* [69. Sqrt(x)](#69-sqrtx)
* [70. Climbing Stairs](#70-climbing-stairs)
* [83. Remove Duplicates from Sorted List](#83-remove-duplicates-from-sorted-list)
* [88. Merge Sorted Array](#88-merge-sorted-array)
* [94. Binary Tree Inorder Traversal](#94-binary-tree-inorder-traversal)
* [121. Best Time to Buy and Sell Stock](#121-best-time-to-buy-and-sell-stock)
* [141. Linked List Cycle](#141-linked-list-cycle)
* [150. Evaluate Reverse Polish Notation](#150-evaluate-reverse-polish-notation)
* [206. Reverse Linked List](#206-reverse-linked-list)
* [217. Contains Duplicate](#217-contains-duplicate)
* [238. Product of Array Except Self](#238-product-of-array-except-self)
* [242. Valid Anagram](#242-valid-anagram)
* [344. Reverse String](#344-reverse-string)
* [347. Top K Frequent Elements](#347-top-k-frequent-elements)
* [485. Max Consecutive Ones](#485-max-consecutive-ones)
* [1071. Greatest Common Divisor of Strings](#1071-greatest-common-divisor-of-strings)
* [1299. Replace Elements with Greatest Element on Right Side](#1299-replace-elements-with-greatest-element-on-right-side)
* [1768. Merge Strings Alternately](#1768-merge-strings-alternately)
* [1929. Concatenation of Array](#1929-concatenation-of-array)


## 1768. Merge Strings Alternately
```yaml
Задача : Вернуть строку,чередуя символы из строк
Решение : Проходимся до длины наименьший записывая символы поочереди,а потом оставшуюся
```
<details>
<summary><b>развернуть</b></summary>

[Задача 1768](https://leetcode.com/problems/merge-strings-alternately/description/)

**Example 1**:
Input: word1 = "abc", word2 = "pqr"
Output: "apbqcr"
Explanation: The merged string will be merged as so:

word1:  a   b   c

word2:    p   q   r

merged: a p b q c r

### решение 1(кастыльное)

```python
class Solution(object):
    def mergeAlternately(self, word1, word2):
        string = ""
        cnt1 = 0
        cnt2 = 0
        for i in range(len(word1)+len(word2)):
            if (cnt1 < len(word1)) and (cnt2 >= len(word2) or i%2 == 0):
                string+=word1[cnt1]
                cnt1+=1
                continue
            string += word2[cnt2]
            cnt2+=1
        return string
```
### решение 2(через zip)

```python
class Solution:
    def mergeAlternately(self, word1: str, word2: str) -> str:
        lst = []
        for char1,char2 in zip(word1,word2):
            lst.append(char1+char2) 
        lst.append(word1[len(word2):])
        lst.append(word2[len(word1):])
        return "".join(lst) 
```
### новые функции\методы
```python
zip(word1,word2) #склеиввает поочередно 2 объекта с разных объектов(в примере строки word1,word2) и возвращает некий zip объект
```
```python
"".join(lst) #склеивает все элементы lst и раздеяет символом в кавычках(в примере пустота)
```
</details>

## 1071. Greatest Common Divisor of Strings
```yaml
Задача : Вернуть максимальную подстроку из которой состоят входные строки
Решение : Если строки одинаковы в обе стороны,то максимальный общий кирпичик - НОД длин строк
```
<details>
<summary><b>развернуть</b></summary>

[Задача 1071](https://leetcode.com/problems/greatest-common-divisor-of-strings/description/)

**Example 1**:
Input: str1 = "ABCABC", str2 = "ABC"
Output: "ABC"

**Example 2**:
Input: str1 = "ABABAB", str2 = "ABAB"
Output: "AB"

### решение 1(кастыльное,на новом питоне вообще не сработает)

```python
class Solution(object):
    def gcdOfStrings(self, str1, str2):
        """
        :type str1: str
        :type str2: str
        :rtype: str
        """
        i = 0
        string = ""
        string_zap = ""
        while str1[i] == str2[i]:
            string_zap+=str1[i]
            i+=1
            if (string_zap * (len(str1)/len(string_zap)) == str1) and (string_zap * (len(str2)/len(string_zap))==str2):
                string = string_zap
            if(i >= len(str1) or i >= len(str2)):
                break
        return string
```
### 2 решение(через gcd)
```python
class Solution:
    def gcdOfStrings(self, str1: str, str2: str) -> str:
        if str1 + str2 != str2 + str1:
            return ""
        gcd_lenght = gcd(len(str1),len(str2))
        return str1[:gcd_lenght]
```
### новые функции\методы

```python
gcd(num,num2) #возврашает Наибольший Общий Делитель двух чисел 
```

### решение на с++
```c++
class Solution {
public:
    string gcdOfStrings(string str1, string str2) {
        if (str1 + str2 != str2 + str1) {
            return "";
        }
        auto gcd = [](int len1, int len2) {
            while (len2 != 0) {
                int temp = len1 % len2;
                len1 = len2;
                len2 = temp;
            }
            return len1;
        };
        int lenGCD = gcd(str1.length(), str2.length());
        return str1.substr(0, lenGCD);        
    }
};
```

</details>

## 344. Reverse String
```yaml
Задача : Вернуть перевернутую строку
Решение : втсроенные функции,что python,что с++
```
<details>
<summary><b>развернуть</b></summary>

[Задача 344](https://leetcode.com/problems/reverse-string/description/)

**Example 1**:
Input: s = ["h","e","l","l","o"]
Output: ["o","l","l","e","h"]

### 1 решение
```python
class Solution:
    def reverseString(self, s: List[str]) -> None:
        """
        Do not return anything, modify s in-place instead.
        """
        s[:] = s[::-1]
        return s
```

### 2 решение
```python
class Solution:
    def reverseString(self, s: List[str]) -> None:
        """
        Do not return anything, modify s in-place instead.
        """
        return s.reverse()
```
### новые методы\функции

```python
s.reverse() #переворачивает массив
s[:] = s[::-1] #аналог
```
</details>

## 1. Two Sum
```yaml
Задача : Найти пару чисел,которая в сумме даст target
Решение : Вычесть из target элемент массива и искать разность
```
<details>
<summary><b>развернуть</b></summary>

[Задача 1](https://leetcode.com/problems/two-sum/description/)

**Example 1**:
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].
**Example 2**:
Input: nums = [3,2,4], target = 6
Output: [1,2]

### решение полукастыльное
```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        lst = []
        ln = len(nums)
        for i in range(ln):
            sm = target - nums[i]
            if sm not in nums[i+1::]: continue
            j = 1
            while j+i < ln:
                if nums[j+i] != sm: 
                    j+=1
                else:
                    lst.append(i)
                    lst.append(i+j)
                    break
            if len(lst) != 0 :break
        return lst
```

### хорошее решение
```python
from typing import List

class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        num_map = {}
        for i, num in enumerate(nums):
            complement = target - num
            if complement in num_map:
                return [num_map[complement], i]
            num_map[num] = i
# кладем в множество индекс по индексу числа,а потом если число ровно цели,то обращаемся по числу к индексу
```
### новые методы
```python
enumerate(lst) #разбитие на индекс и значение, пример:
for i, num in enumerate(nums):
    print(f"index:{i},value:{num}")
```
</details>

## 9. Palindrome Number
```yaml
Задача : Проверить является ли число полиномом(одинаково с обоих сторон)
Решение : Перевести в строку и сравнить 
```
<details>
<summary><b>развернуть</b></summary>

[Задача 9](https://leetcode.com/problems/palindrome-number/description/)

**Example 1**:
Input: x = 121
Output: true
Explanation: 121 reads as 121 from left to right and from right to left.

### решение
```python
class Solution:
    def isPalindrome(self, x: int) -> bool:
        string = str(x)
        return (string == string[::-1])
```
</details>

## 13. Roman to Integer
```yaml
Задача : Вернуть римское число по обычному
Решение : Если число пограничное(9/90...),то пишем более ранний символ,иначе обычный по разряду
```
<details>
<summary><b>развернуть</b></summary>

[Задача 13](https://leetcode.com/problems/roman-to-integer/description/)

**Example 1**:
Input: s = "III"
Output: 3
Explanation: III = 3.

### решение
```python
class Solution:
    def romanToInt(self, s: str) -> int:
        cnt = 0
        dic = {
            'I':1,
            'V':5,
            'X':10,
            'L':50,
            'C':100,
            'D':500,
            'M':1000
        }
        for i in range(len(s)):
            if i < len(s)-1 and dic[s[i]] < dic[s[i+1]]:
                cnt-= dic[s[i]]
            else:
                cnt+= dic[s[i]]       
        return cnt
```
#### та же идея,но костыльно
```python
        cnt = 0
        cnt+=(s.count('M')*1000)
        cnt+=(s.count('D')*500)
        cnt+=(s.count('C')*100)
        cnt+=(s.count('L')*50)
        cnt+=(s.count('X')*10)
        cnt+=(s.count('V')*5)
        cnt+=(s.count('I')*1)
        cnt-=(s.count("CM")*200)
        cnt-=(s.count("CD")*200)
        cnt-=(s.count("XC")*20)
        cnt-=(s.count("XL")*20)
        cnt-=(s.count("IV")*2)
        cnt-=(s.count("IX")*2)
        return cnt
```
</details>

## 14. Longest Common Prefix
```yaml
Задача : Вернуть наибольший общий префикс
Решение : Берем первый элемент и проходимся по списку обрезая его на разное кол-во символом
```
<details>
<summary><b>развернуть</b></summary>

[Задача 14](https://leetcode.com/problems/longest-common-prefix/description/)

**Example 1**:
Input: strs = ["flower","flow","flight"]
Output: "fl"

### решение 1
```python
class Solution:
    def longestCommonPrefix(self, strs: List[str]) -> str:
        string = ""
        st = strs[0]
        cnt = 0
        for i in st:
            for j in range(1,len(strs)):
                if len(string) >= len(strs[j]): return string
                if i != strs[j][cnt]:return string
            string+=i
            cnt+=1
        return string
#перебираем по букве и если совпало со всеми прибавляем
```
### решение 2
```python
class Solution:
    def longestCommonPrefix(self, strs):
        if not strs:
            return ""
        prefix = strs[0]
        for string in strs[1:]:
            while string.find(prefix) != 0:
                prefix = prefix[:-1]
                if not prefix:
                    return ""
        return prefix
# префикс уменьшается от каждого слова
```

### новые приколы
```python
string = "12345"
print(string[:-1]) #1234

string.find(prefix) ## аналог prefix in string,только возвращает не bool,а индекс начала вхождения
```
</details>

## 20. Valid Parentheses
```yaml
Задача : Проверить валидность расстановки скобок
Решение : Кладем в стэк,если нашлась пара - берем из него
```
<details>
<summary><b>развернуть</b></summary>

[Задача 20](https://leetcode.com/problems/valid-parentheses/description/)

**Example 1**:
Input: s = "()"
Output: true
**Example 2**:
Input: s = "()[]{}"
Output: true
**Example 3**:
Input: s = "(]"
Output: false

### решение моё(4мс вместо 0мс)
```python
        id1 = 0
        id2 = 0
        id3 = 0
        while (id1 + id2 + id3) != -3:
            id1 = s.find("()")
            if id1 != -1:s = s[:id1]+s[id1+2:]
            id2 = s.find("[]")
            if id2 != -1:s = s[:id2]+s[id2+2:]
            id3 = s.find("{}")
            if id3 != -1:s = s[:id3]+s[id3+2:]
            if s == "": return True
        return False
```

### решение магистра
```python
        mapping = {')': '(', '}': '{', ']': '['}
        stack = []

        for char in s:
            if char in mapping.values():
                stack.append(char)
            elif char in mapping:
                if not stack or mapping[char] != stack.pop():
                    return False
        return not stack
#кладем в stack скобки и убиваем парные,то есть там максиумум одновременно 3 разных вида скобок,которые при появлении правых половинок удаляются
```
</details>

## 21. Merge Two Sorted Lists
```yaml
Задача : Объединить два связных списка по возрастанию значений
Решение : Два указателя,где значение меньше - пишем и двигаем
```
<details>
<summary><b>развернуть</b></summary>

[Задача 21](https://leetcode.com/problems/merge-two-sorted-lists/description/)

**Example 1**:
Input: list1 = [1,2,4], list2 = [1,3,4]
Output: [1,1,2,3,4,4]

### решение
```python 
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        if not list1 and not list2:
            return list1
        if not list1 or not list2:
            return list1 if not list2 else list2
        dum = ListNode()
        lst = dum
        while list1 and list2:
            if list1.val < list2.val:
              lst.next = list1
              list1 = list1.next
              lst = lst.next
            else:
                lst.next = list2
                list2 = list2.next
                lst = lst.next
        if list1: lst.next = list1
        if list2: lst.next = list2
        return dum.next
#если значение меньше - пишшем в lst,двигаем укаазтель и в list и в lst
#в конце дописываем остаток,тобиш просто присваиваем указатель за которым цепочка оставшихся
#тк двигаем указатель lst необходимо заранее создать доп узел,от которого уже и вернем ответ
```
### новые фишки
```python
from typing import Optional # обертка для списков с доп параметрами для каждого элементе
в данном случае ListNode - список, элемент которого хранит значение val и ссылку на следующий элемент next

также в данном примере приведен паттерн решение dum - дополнительный узел
```
</details>

## 26. Remove Duplicates from Sorted Array
```yaml
Задача : Удалить дубликаты из списка in place в отсортированном списке
Решение : Два указателя,один на голову уникальных элементов,второй на все поочереди
Если равны - двигаем второй,иначе первый
```
<details>
<summary><b>развернуть</b></summary>

[Задача 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/description/)

**Example 1**:
Input: nums = [1,1,2]
Output: 2, nums = [1,2,_]
Explanation: Your function should return k = 2, with the first two elements of nums being 1 and 2 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).

### 1 кастыльное решение
```python
dublicate = set()
        k = 0
        cnt = 0
        for i in range(len(nums)):
            if nums[cnt] in dublicate: 
                nums.pop(cnt)
                continue
            else: 
                dublicate.add(nums[cnt])
                cnt+=1
                k+=1
                continue
            if(len(nums) - cnt) <= 1:break
        return k
```

### 2 умное решение через 2 указателя
```python
class Solution:
    def removeDuplicates(self, nums: List[int]) -> int:
        i = 1
        for j in range(1,len(nums)):
            if nums[j] != nums[i-1]:
                nums[i] = nums[j]
                i+=1
        return i
#по условию допускается,что элементы после k будут мусорными
```

### 3 самое быстрое решение (опять я слишком усложняю)
```python
class Solution:
    def removeDuplicates(self, nums: List[int]) -> int:
        nums[:] = sorted(set(nums))
        return len(nums)
```

### новые фишки

```python
dudl = set() / dubl = {1,2,3} - создание множеств
.add() - добавить / .remove() или .discard() - удаление / .clear() - очистка #основные операции с множествами

 nums[:] - дубликат,также можно .copy()
 ```
</details>

## 27. Remove Element
```yaml
Задача : Удалить все value из списка
Решение : Два указателя(см 26),но теперь голова не value элементов
```
<details>
<summary><b>развернуть</b></summary>

[Задача 27](https://leetcode.com/problems/remove-element/description/)

**Example 1**:
Input: nums = [3,2,2,3], val = 3
Output: 2, nums = [2,2,_,_]
Explanation: Your function should return k = 2, with the first two elements of nums being 2.
It does not matter what you leave beyond the returned k (hence they are underscores).
 
### решение моё(опять кастыль)
```python
class Solution:
    def removeElement(self, nums: List[int], val: int) -> int:
        if not nums:return 0
        start = 0
        stop = len(nums) -1
        while start <= stop:
            while nums[stop] == val and start <= stop:stop-=1
            if stop < start: break
            if nums[start] == val:
                tmp = nums[start]
                nums[start] = nums[stop]
                nums[stop] = tmp
                start+=1
                stop-=1
            else:start+=1
        if start == 0 and nums[start] == val:return 0
        return start
```

### простое элегантное решение магистра
```python
class Solution:
    def removeElement(self, nums: List[int], val: int) -> int:
        k = 0

        for i in range(len(nums)):
            if nums[i] != val:
                nums[k] = nums[i]
                k += 1
        
        return k
```
</details>


## 121. Best Time to Buy and Sell Stock
```yaml
Задача : Вернуть максимальный профит от покупки и продажи,
где i индекс - стоимость в i день
Решение : Предпоолагаем поокупку в 1 день,смотрим макс прибыль
при продаже в любой другой и так для каждого следующего
```
<details>
<summary><b>развернуть</b></summary>

[Задача 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/)

**Example 1**:
Input: prices = [7,1,5,3,6,4]
Output: 5
Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5.
Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.
**Example 2**:
Input: prices = [7,6,4,3,1]
Output: 0
Explanation: In this case, no transactions are done and the max profit = 0.

### решение
```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        buy = prices[0]
        cost = 0
        for i in prices[1:]:
            buy = min(buy,i)
            cost = max(cost,i - buy)
        return cost
```
</details>

## 141. Linked List Cycle
```yaml
Задача : Определить есть ли цикл в связном списке
Решение : Два указателя,один бежит на 1,второй на 2,если встречаются - цикл,иначе дойдут до конца
```
<details>
<summary><b>развернуть</b></summary>

[Задача 141](https://leetcode.com/problems/linked-list-cycle/description/)

**Example 1**:
Input: head = [3,2,0,-4], pos = 1
Output: true
Explanation: There is a cycle in the linked list, where the tail connects to the 1st node (0-indexed).
**Example 2**:
Input: head = [1,2], pos = 0
Output: true
Explanation: There is a cycle in the linked list, where the tail connects to the 0th node.

### решение через 2 указателя(стандартный ход)
```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
    
        fast = head
        slow = head
        
        while fast and fast.next:
            fast = fast.next.next
            slow = slow.next
            
            if fast == slow:
                return True
    
        return False
#проверям есть цикл или нет
```

### решение через хэш таблицу
```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        visited_nodes = set()
        current_node = head
        while current_node:
            if current_node in visited_nodes:
                return True
            visited_nodes.add(current_node)
            current_node = current_node.next
        return False
#множество со связными элементами - хэш таблица
#если следующий уже был в таблице,значит цикл - всё просто
```
</details>

## 206. Reverse Linked List
```yaml
Задача : Перевернуть связный список
Решение : Три указателя на последовательные элементы,второй теперь указывает на первый,
а первый на нулевой,после чего передвигаем 1 и 2 к третьему
```
<details>
<summary><b>развернуть</b></summary>

[Задача 206](https://leetcode.com/problems/reverse-linked-list/description/)

**Example 1**:
Input: head = [1,2,3,4,5]
Output: [5,4,3,2,1]

**Example 2**:
Input: head = [1,2]
Output: [2,1]

### решение моё(опять намудрил с тремя указателями)
```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if head is None:return None
        if head.next is None: return head
        fast = head.next
        slow = head
        prev = None
        if fast:
            while fast.next:
                slow.next = slow
                slow.next.next = prev
                prev = slow
                slow = fast
                fast = fast.next
        slow.next = prev
        fast.next = slow
        return fast
```
### правильное решение без лишних строк
```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if head is None:return None
        if head.next is None: return head
        prev = None
        slow = head
        while slow.next:
            fast = slow.next
            slow.next = prev
            
            prev = slow
            slow = fast
        slow.next = prev
        return slow
#fast нужен чтобы просто не потерять откуда считать
#prev slow fast
#None   0    1       направляем slow в prev
```
</details>

## 28. Find the Index of the First Occurrence in a String
```yaml
Задача : Найти индекс первого вхождения строки
Решение : Ищем строку,нашли - вычитаем ее длину из ответа
```
<details>
<summary><b>развернуть</b></summary>

[Задача 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/description/)

**Example 1**:
Input: haystack = "sadbutsad", needle = "sad"
Output: 0

**Example 2**:
Input: haystack = "leetcode", needle = "leeto"
Output: -1

### решение моё(оно же идеальное)
```c++
class Solution {
public:
    int strStr(string haystack, string needle) {
        if(needle.size() > haystack.size()){return -1;}
        if(needle.empty() || needle == haystack){return 0;}
        int size = needle.size();
        for(int i = 0;i<haystack.size()-size+1;++i){
            string res = haystack.substr(i,size);
            if(res == needle){return i;}
        }
        return -1;
    }
};
```
### решение на питоне той же задачки
```python
class Solution:
    def strStr(self, haystack, needle):
        for i in range(len(haystack) - len(needle) + 1):
            if haystack[i:i+len(needle)] == needle:
                return i
        return -1
```
</details>

## 35. Search Insert Position
```yaml
Задача : Найти на какой позиции стоит или стоял бы элемент в отсортированном списке
Решение : Бинарный поиск
```
<details>
<summary><b>развернуть</b></summary>

[Задача 35](https://leetcode.com/problems/search-insert-position/description/)

**Example 1**:
Input: nums = [1,3,5,6], target = 5
Output: 2

**Example 2**:
Input: nums = [1,3,5,6], target = 2
Output: 1

### решение моё(оно же идеальное,даже компактнее многих из топа)
```c++
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        if(nums.empty()){return 0;}
        int first = 0;
        int end = nums.size()-1;
        while(first <= end){
            int ind = first + (end - first)/2;
            if(nums[ind] < target){first = ind+1;}
            else if(nums[ind] > target){end = ind-1;}
            else{return ind;}
        }
        return first;
    }
};
```
### решение на питоне той же задачки(обычный бинарный поиск)
```python
class Solution:
    def searchInsert(self, nums, target):
        start = 0
        end = len(nums) - 1
        mid = 0
        while start <= end:
            mid = start + (end - start) // 2
            if nums[mid] == target:
                return mid
            elif nums[mid] < target:
                start = mid + 1
            else:
                end = mid - 1
        return mid + 1 if target > nums[mid] else mid
```
</details>


## 58. Length of Last Word
```yaml
Задача : Найти длину последнего слова в строке с пробелами
Решение : идем с конца,начало встретили букву,конец - встретили пробел 
```
<details>
<summary><b>развернуть</b></summary>

[Задача 58](https://leetcode.com/problems/length-of-last-word/description/)

**Example 1**:
Input: s = "Hello World"
Output: 5

**Example 2**:
Input: s = "   fly me   to   the moon  "
Output: 4

### решение моё(оно же идеальное)
```c++
class Solution {
public:
    int lengthOfLastWord(string s) {
        int size = s.length();
        int count = 0;
        for(int i = size-1;i>=0;--i){
            if(s[i] == ' ' && count == 0){continue;}
            if(s[i] == ' '){break;}
            count++;
        }
        return count;
    }
};
```
### решение на питоне той же задачки
```python
class Solution:
    def lengthOfLastWord(self, s: str) -> int:
        words = s.split()
        if not words:
            return 0
        return len(words[-1])
```
</details>

## 66. Plus One
```yaml
Задача : В списке записано число по цифре,прибавить 1 к нему in place
Решение : Идем с конца,(0-8) - +1,если 9,то 0 и переносим разряд
```
<details>
<summary><b>развернуть</b></summary>

[Задача 66](https://leetcode.com/problems/plus-one/description/)

**Example 1**:
Input: digits = [1,2,3]
Output: [1,2,4]

**Example 2**:
Input: digits = [9]
Output: [1,0]

### решение моё(оно же идеальное)
```c++
class Solution {
public:
    vector<int> plusOne(vector<int>& digits) {
        int size = digits.size();
        if(digits[size-1] != 9){digits[size-1]++;return digits;}
        auto it = digits.end()-1;
        while(*it == 9){
            *it = 0;
            if(it == digits.begin()){++(*it);digits.push_back(0);return digits;}
            it--;
        }
        ++(*it);
        return digits;
    }
};

прикольное наблюдение - если делать пуш,то после этого итератор слетает с адреса
```
### решение на питоне той же задачки
```python
class Solution:
    def plusOne(self, digits: List[int]) -> List[int]:
        carry = 1
        for i in range(len(digits) - 1, -1, -1):
            s = digits[i] + carry
            digits[i] = s % 10
            carry = s // 10
        if carry:
            digits = [1] + digits
        return digits
```
</details>

## 2. Add Two Numbers 
```yaml
Задача : Сложить два связных списка как числа в новый связный список
Решение : Складываем как столбиком,переносим разряды
```
```diff
! middle lvl
```

<details>
<summary><b>развернуть</b></summary>

[Задача 2](https://leetcode.com/problems/add-two-numbers/description/)

**Example 1**:
Input: l1 = [2,4,3], l2 = [5,6,4]
Output: [7,0,8]
Explanation: 342 + 465 = 807.

**Example 2**:
Input: l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]
Output: [8,9,9,9,0,0,0,1]

### решение моё(немного костыльное,но решил)
```c++
class Solution {
public:
    ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
        int one = l1->val,two = l2->val;
        int ost = (one + two)/10;
        ListNode* start = new ListNode((one+two)%10);
        ListNode* res = start;
        if(l1){one = l1->val;l1 = l1->next;}
        if(l2){two = l2->val;l2 = l2->next;}
        while(l1|| l2){
            one = 0,two = 0;
            if(l1){one = l1->val;l1 = l1->next;}
            if(l2){two = l2->val;l2 = l2->next;}
            ListNode* res = new ListNode((one+two+ost)%10);
            ost = (one+two+ost)/10;
            start->next = res;
            start = start->next;
        }
        if(ost!=0){
            ListNode* finish = new ListNode(ost);
            start->next = finish;
        }
        return res;
    }
};

прикольное наблюдение - если использовать if(l1.next == nullptr),то это работает в разы дольше,чем просто if(l1)
```
### более чистое решение той же задачки
```c++
class Solution {
public:
    ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
        ListNode* head = new ListNode(0);
        ListNode* start = head;
        int ost = 0;
        while(l1 || l2 || ost != 0){
            int one = (l1) ? l1->val : 0;
            int two = (l2) ? l2->val : 0;
            ListNode* res = new ListNode((one+two+ost)%10);
            ost = (one+two+ost)/10;

            start->next = res;
            start = start->next;

            l1 = (l1) ? l1->next : nullptr;
            l2 = (l2) ? l2->next : nullptr;

        }
        ListNode* result =head->next;
        delete head;
        return result;
    }
};
```
### решение на питоне
```python
class Solution:
    def addTwoNumbers(self, l1: ListNode, l2: ListNode) -> ListNode:
        dummy = cur =ListNode(0)
        carry = 0
        while l1 or l2 or carry:
            if l1:
                carry += l1.val
                l1 = l1.next
            if l2:
                carry += l2.val
                l2 = l2.next
            cur.next = ListNode(carry%10)
            cur = cur.next
            carry //=10
        return dummy.next
```
</details>

## 67. Add Binary
```yaml
Задача : Сложить двоичные числа
Решение : Правило обычного столбика,только в двоичной, 1+1 - перенос разряда и пишем 0
```
```diff
! middle lvl
```
<details>
<summary><b>развернуть</b></summary>

[Задача 67](https://leetcode.com/problems/add-binary/description/)

**Example 1**:
Input: a = "11", b = "1"
Output: "100"

**Example 2**:
Input: a = "1010", b = "1011"
Output: "10101"

### решение
```c++
class Solution {
public:
    string addBinary(string a, string b) {
        int sizea = a.length()-1;
        int sizeb = b.length()-1;
        string res = "";
        int ost = 0;
        while(sizea >= 0 || sizeb >= 0 || ost == 1){
            if(sizea >= 0){
                ost += a[sizea--]-'0';
            }
            if(sizeb >= 0){
                ost += b[sizeb--]-'0';
            }
            res += (ost%2) + '0';
            ost = ost/2;
        }
        reverse(begin(res),end(res));
        return res;
    }
};

```

### решение на питоне
```python
class Solution:
  def addBinary(self, a: str, b: str) -> str:
    s = []
    carry = 0
    i = len(a) - 1
    j = len(b) - 1

    while i >= 0 or j >= 0 or carry:
      if i >= 0:
        carry += int(a[i])
        i -= 1
      if j >= 0:
        carry += int(b[j])
        j -= 1
      s.append(str(carry % 2))
      carry //= 2

    return ''.join(reversed(s))
```
</details>


## 69. Sqrt(x)
```yaml
Задача : Найти корень числа с окрулением вниз до целого
Решение : Бинарный поиск корня
```
<details>
<summary><b>развернуть</b></summary>

[Задача 69](https://leetcode.com/problems/sqrtx/description/)

**Example 1**:
Input: x = 4
Output: 2

**Example 2**:
Input: x = 8
Output: 2


### решение
```c++
class Solution {
public:
    int mySqrt(int x) {
        if(x == 0 || x == 1){return x;}
        int start = 2,end = x;
        long long mid;

        while(start <= end){
            mid = start + (end - start) / 2;
            if(mid*mid == x){return mid;}
            if(mid*mid < x){start = mid+1;continue;}
            else if(mid*mid > x){end = mid -1;}
        }
        return end;
    }
};
```

### решение на питоне
```python
class Solution(object):
    def mySqrt(self, x):
        if x < 2:
            return x
        
        left, right = 1, x // 2
        
        while left <= right:
            mid = (left + right) // 2
            square = mid * mid
            
            if square == x:
                return mid
            elif square < x:
                left = mid + 1
            else:
                right = mid - 1
        
        return right 
```
</details>

## 70. Climbing Stairs
```yaml
Задача : Дано ко-во ступеней лестницы,можно делать 1 или 2 шага за раз,
каким кол-вом способов можно пройти по ней
Решение : простое динамическое программирование
```
<details>
<summary><b>развернуть</b></summary>

[Задача 70](https://leetcode.com/problems/climbing-stairs/description/)

**Example 1**:
Input: n = 2
Output: 2
Explanation: There are two ways to climb to the top.
1. 1 step + 1 step
2. 2 steps


### решение(мое,хорошое,но вектор лишний)
```c++
class Solution {
public:
    int climbStairs(int n) {
        if(n <= 2){return n;}
        vector<int> dp(n);
        dp[0] = 1;dp[1] = 2;
        for(int i = 2;i<n;++i){
            dp[i] = dp[i-1] + dp[i-2];
        }
        return dp[n-1];
    }
};
```

### идеальное решение без лишней памяти
```c++
class Solution {
public:
    int climbStairs(int n) {
        if(n <= 2){return n;}
        int prev_prev =  1,prev = 2;
        int cur = 2;
        for(int i = 2;i<n;++i){
            cur = prev + prev_prev;
            prev_prev = prev;
            prev = cur;
        }
        return cur;
    }
};
```
</details>

## 83. Remove Duplicates from Sorted List
```yaml
Задача : Убрать повторы из отсортированного связного списка
Решение : два указателя,медленный и быстрый,как в задаче с массивами
```
<details>
<summary><b>развернуть</b></summary>

[Задача 83](https://leetcode.com/problems/remove-duplicates-from-sorted-list/description/)

**Example 1**:
Input: head = [1,1,2]
Output: [1,2]


### решение(мое,хорошое)
```c++
class Solution {
public:
    ListNode* deleteDuplicates(ListNode* head) {
        if(!head){return head;}
        if(!head->next){return head;}
        ListNode* res = head;
        ListNode* slow = head;
        ListNode* fast = head->next;
        while(fast != nullptr){
            if(fast->val != slow->val){
                slow = slow->next;
                slow->val = fast->val;
            }
            else{fast = fast->next;}
        }
        slow->next = nullptr;
        return res;
    }
};
```
</details>

## 88. Merge Sorted Array
```yaml
Задача : Слить два отсортированных списка в один
Решение : два указателя,по одному на список
```
<details>
<summary><b>развернуть</b></summary>

[Задача 88](https://leetcode.com/problems/merge-sorted-array/description/)

**Example 1**:
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
уточнение - nums1 специально m+n места для merge


### решение(мое,короткое,но сложность (m+n)log(m+n) )
```c++
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        for(int i = 0;i<n;++i){nums1[m+i] = nums2[i];}
        sort(nums1.begin(),nums1.end());
    }
};
```
### решение(не совсем мое,подсмотрел,но сложность (m+n))
```c++
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        while(m > 0 && n > 0){
            if(nums1[m-1] < nums2[n-1]){nums1[m+n-1] = nums2[n-1];n--;}
            else{nums1[m+n-1] = nums1[m-1];m--;}
        }
        while(n > 0){
            nums1[n-1] = nums2[n-1];n--;
        }        
    }
};
```
</details>

## 485. Max Consecutive Ones
```yaml
Задача : Найти макс последовательность из единиц
Решение : базовый прозод с обнулением счетчика
```
<details>
<summary><b>развернуть</b></summary>

[Задача 485](https://leetcode.com/problems/max-consecutive-ones/description/)

**Example 1**:
Input: nums = [1,1,0,1,1,1]
Output: 3

**Example 2**:
Input: nums = [1,0,1,1,0,1]
Output: 2

### решение(мое,оно же идеально за n )
```c++
class Solution {
public:
    int findMaxConsecutiveOnes(vector<int>& nums) {
        int count = 0;
        int max = 0;
        int size = nums.size();
        for(int i = 0;i < size;++i){
            if(nums[i] == 1){count++;}
            else{
                max = (count > max) ? count : max;
                count = 0;
            }
        }
        max = (count > max) ? count : max;
        return max;
    }
};
```
</details>

## 217. Contains Duplicate
```yaml
Задача : Сказать есть ли в массиве повторы чисел
Решение : Сортировка и линейный проход 
```
<details>
<summary><b>развернуть</b></summary>

[Задача 217](https://leetcode.com/problems/contains-duplicate/description/)

**Example 1**:
Input: nums = [1,2,3,1]
Output: true

**Example 2**:
Input: nums = [1,2,3,4]
Output: false

### решение(мое,оно же идеально за n*logn )
```c++
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        int size = nums.size();
//здесь многие авторы не создаю новый массив,но я считаю,что функции
//проверки не должны изменять исходный массив 
        vector<int> res(nums);
        sort(res.begin(),res.end());
        for(int i = 0;i<size-1;++i){
            if(res[i] == res[i+1]){return true;}
        }
        return false;
    }
};
```
</details>

## 1299. Replace Elements with Greatest Element on Right Side
```yaml
Задача : Перезаписать все элементы на максимальный среди тех,что справа от него
Решение : идем с конца,запоминаем максимум
```
<details>
<summary><b>развернуть</b></summary>

[Задача 1299](https://leetcode.com/problems/replace-elements-with-greatest-element-on-right-side/description/)

**Example 1**:
Input: arr = [17,18,5,4,6,1]
Output: [18,6,6,6,1,-1]
17 - больший справа 18
18 - больший справа 6 и тд

### решение(мое,оно же идеальное за n)
```c++
class Solution {
public:
    vector<int> replaceElements(vector<int>& arr) {
        int max = -1,tmp;
        int size = arr.size();
        for(int i = size-1;i >=0 ;--i){
            tmp = arr[i];
            arr[i] = max;
            max = (tmp > max) ? tmp : max;
        }
        return arr;
    }
};
```
</details>

## 1929. Concatenation of Array
```yaml
Задача : Вернуть массив ,как два исходных массива
Решение : идем линейным циклом,всё
```
<details>
<summary><b>развернуть</b></summary>

[Задача 1929](https://leetcode.com/problems/concatenation-of-array/description/)

**Example 1**:
Input: nums = [1,2,1]
Output: [1,2,1,1,2,1]

### решение(мое,оно же идеальное за n)
```c++
class Solution {
public:
    vector<int> getConcatenation(vector<int>& nums) {
        int size = nums.size();
        vector<int> res(size*2);
        for(int i = 0;i<size;++i){
            res[i] = nums[i];
            res[i+size] = nums[i];
        }
        return res;
    }
};
```
</details>

## 242. Valid Anagram
```yaml
Задача : Проверить,являются ли строки анаграммами
Решение : создаем массив,где индекс - номер буквы
```
<details>
<summary><b>развернуть</b></summary>

[Задача 242](https://leetcode.com/problems/valid-anagram/description/)

**Example 1**:
Input: s = "anagram", t = "nagaram"
Output: true

### решение(мое гениальное решение за n)
```c++
class Solution {
public:
    bool isAnagram(string s, string t) {
        int len = s.length();
        if(s.length() != t.length()){return false;}
        vector<int> res(128);
        for(int i = 0;i<len;++i){
            res[s[i] - 'a']++;
        }
        for(int i = 0;i<len;++i){
            if(res[t[i] - 'a'] == 0){return false;}
            else{
                res[t[i] - 'a']--;
            }
        }
        return true;
    }
};
```
</details>

## 49. Group Anagrams
```yaml
Задача : Дается массив строк,нужно разбить на массивы по признаку анаграм
Решение : анаграмы в сортированном виде это одни и те же строки,
поэтому обращение к хеш-таблице по этому ключу одинаково 
```
```diff
! middle lvl
```
<details>
<summary><b>развернуть</b></summary>

[Задача 49](https://leetcode.com/problems/group-anagrams/description/)

**Example 1**:
Input: strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]

### решение(не мое,подсмотрел это гениальное решение)
```c++
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        unordered_map<string,vector<string>> map;
        for(auto& it : strs){
            string key = it;
            sort(key.begin(),key.end());
            map[key].push_back(it);
        }
        vector<vector<string>> res;
        for(auto& elem :map){
            res.push_back(elem.second);
        }
        return res;
    }
};
```
### решение(мое,рабочее,но по сложности n^2 многовато,не проходит)
```c++
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        int len = strs.size();
        bool flag;
        vector<vector<string>> res;
        for(int i = len-1;i >=0;--i){
            flag = true;
            int size = res.size();
            for(int j = 0;j<size;++j){
                if(isAnagram(res[j][0],strs[i])){res[j].push_back(strs[i]);flag = false;break;}
            }
            if(flag){res.push_back({strs[i]});}
        }
        return res;
    }
};
```
</details>

## 94. Binary Tree Inorder Traversal

```yaml
Задача : пройтись по дереву и вывести все значения узлов
Решение : считали слева,свое и справо,дальше рекурсия 
```
<details>
<summary><b>развернуть</b></summary>

[Задача 94](https://leetcode.com/problems/binary-tree-inorder-traversal/description/)

**Example 1**:
Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
Output: [4,2,6,5,7,1,3,9,8]
null здесь это нету узла,то есть у 1 дети 2,3,у 2 4,5 и тд

### решение(мое,идеально)
```c++
class Solution {
public:
    vector<int> inorderTraversal(TreeNode* root) {
        vector<int> one;vector<int> two;
        vector<int> res;
        if(!root){return res;}
        if(root->left){one = inorderTraversal(root->left);}
        if(root->right){two = inorderTraversal(root->right);}
        int sz1 = one.size()-1;int sz2 = two.size()-1;
        for(auto& it : one){res.push_back(it);}
        res.push_back(root->val);
        for(auto& it : two){res.push_back(it);}
        return res;
    }
};
```
</details>

## 347. Top K Frequent Elements

```yaml
Задача : Вернуть k самых частых элементов в массиве
Решение : сначала хеш таблица(число и частота),потом приоритетная очередь сортирует
```
```diff
! middle lvl
```
<details>
<summary><b>развернуть</b></summary>

[Задача 347](https://leetcode.com/problems/top-k-frequent-elements/)

**Example 1**:
Input: nums = [1,2,1,2,1,2,3,1,3,2], k = 2
Output: [1,2]

**Example 2**:
Input: nums = [1,1,1,2,2,3], k = 2
Output: [1,2]

### решение(подсмотрел,через приоритетную очередь)
```c++
для примера 1:
map - {1:4},{2:4},{3:2}
очередь создает из этого пары и 
на основе компоратора выбирает с наибольший частотой

class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int,int> m;
        for(auto& num : nums){
            m[num]++;
        }
        auto comparable = [](pair<int,int> one,pair<int,int> two){
            return(one.second < two.second);
        };
        priority_queue<pair<int,int>,vector<pair<int,int>>,decltype(comparable)> q(comparable);
        for(auto& par : m){
            q.push(par);
        }
        vector<int> res;
        for(int i =0 ;i < k;++i){
            res.push_back(q.top().first);
            q.pop();
        }
        return res;
    }
};
```
### решение(тоже не мое,тут очередь заменяют массивом)
```c++
индекс freq - частота,а элемент - массив чисел с этой частотой

для примера 1:
map - {1:4},{2:4},{3:2}
freq - [
    [],[],[3],[1,2]
]

class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        if(nums.size() < 2){return nums;}
        int size = nums.size();
        unordered_map<int,int> map;
        for(auto& it : nums){
            map[it]++;
        }
        vector<vector<int>> freq(size+1);
        for(auto& it : map){
            freq[it.second].push_back(it.first);
        }
        vector<int> res;
        for(int i = size;i>=0;--i){
            for(auto& it : freq[i]){
                res.push_back(it);k--;
                if(k == 0){return res;}
            }
        }
        return {};
    }
};
```

</details>


## 238. Product of Array Except Self

```yaml
Задача : Вернуть массив где i индекс это произведение всех элементов не по этому индексу
Решение : Проходимся по массиву по разу в обе стороны,увеличивая множитель
```
```diff
! middle lvl
```
<details>
<summary><b>развернуть</b></summary>

[Задача 238](https://leetcode.com/problems/product-of-array-except-self/)

**Example 1**:
Input: nums = [1,2,3,4]
Output: [24,12,8,6]

### решение(моё за n,но не иидеальное)
```c++
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int size = nums.size();
        if(size <2){return nums;}
        long long product = 1;
        int count = 0;
        for(auto& num:nums){
            if(num == 0){count++;continue;}
            if(count > 1){break;}
            product *= num;
        }
        vector<int> res;
        for(auto& num:nums){
            if(num == 0 && count == 1){res.push_back(product);}
            else if(count == 0){res.push_back(product/num);}
            else{res.push_back(0);}
        }
        return res;
    }
};
```
### решение(не моё,но оно по слоности такое же,только красивее,умнее и быстрее)
```c++
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        vector<int> output(nums.size(), 1);
        int left = 1;
        for (int i = 0; i < nums.size(); i++) {
            output[i] *= left;
            left *= nums[i];
        }
        int right = 1;
        for (int i = nums.size() - 1; i >= 0; i--) {
            output[i] *= right;
            right *= nums[i];
        }
        return output;        
    }
};
```

</details>

## 150. Evaluate Reverse Polish Notation

```yaml
Задача : Посчитать арифметическое выражение,записанное в "польской раскладке"
Решение : Если переменная-кладем в стек,если операция - 
снимаем 2 верхних эелемента,оперируем и кладем результат
```
```diff
! middle lvl
```
<details>
<summary><b>развернуть</b></summary>

[Задача 150](https://leetcode.com/problems/evaluate-reverse-polish-notation/description/)

**Example 1**:
Input: tokens = ["2","1","+","3","*"]
Output: 9
Explanation: ((2 + 1) * 3) = 9

**Example 2**:
Input: tokens = ["4","13","5","/","+"]
Output: 6
Explanation: (4 + (13 / 5)) = 6

### решение(моё,оно же идеальное)
```c++
class Solution {
public:
    int evalRPN(vector<string>& tokens) {
        stack<int> stack;
        int num1,num2;
        for(auto& el:tokens){
            if(el == "+" || el == "-" || el == "*" || el == "/"){
                num1 = stack.top();stack.pop();
                num2 = stack.top();stack.pop();
                if(el == "+"){stack.push(num2+num1);continue;}
                if(el == "-"){stack.push(num2-num1);continue;}
                if(el == "*"){stack.push(num2*num1);continue;}
                if(el == "/"){stack.push(num2/num1);continue;}
            }else{
                stack.push(stoi(el));
            }
        }
        return stack.top();
    }
};
```
</details>

## 36. Valid Sudoku

```yaml
Задача : Проверить игровое поле судоку на корректность
Решение : задаем массивы 9 на 9 по разным условиям и если есть повторение,
то будет обращение по одному индексу
```
```diff
! middle lvl
```
<details>
<summary><b>развернуть</b></summary>

[Задача 36](https://leetcode.com/problems/valid-sudoku/description/)

**Example 1**:
Input: board = 
[["5","3",".",".","7",".",".",".","."]
,["6",".",".","1","9","5",".",".","."]
,[".","9","8",".",".",".",".","6","."]
,["8",".",".",".","6",".",".",".","3"]
,["4",".",".","8",".","3",".",".","1"]
,["7",".",".",".","2",".",".",".","6"]
,[".","6",".",".",".",".","2","8","."]
,[".",".",".","4","1","9",".",".","5"]
,[".",".",".",".","8",".",".","7","9"]]
Output: true

### решение(моё,оно же идеальное)
```c++
// есть решения через хеш таблицы или множества,но суть та же
class Solution {
public:
    bool isValidSudoku(vector<vector<char>>& board) {
        bool strings[9][9],cols[9][9],squares[9][9];
        for(int i = 0;i<9;++i){
            for(int j =0;j<9;++j){
                strings[i][j] = false;
                cols[i][j] = false;
                squares[i][j] = false;
            }
        }
        int simbol,index;
        for(int i = 0;i<9;++i){
            for(int j =0;j<9;++j){
                if(board[i][j] == '.'){continue;}
                simbol = (board[i][j] - '0')-1;
                index = 3*(i/3) + (j/3);
                if(!strings[i][simbol]){strings[i][simbol] = true;}
                else{return false;}

                if(!cols[j][simbol]){cols[j][simbol] = true;}
                else{return false;}

                if(!squares[index][simbol]){squares[index][simbol] = true;}
                else{return false;}
            }
        }
        return true;
    }
};
```
</details>