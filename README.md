# Assignmet-7_Data_Structures-_Strings_-_Tuples
Data Structures - Strings &amp; Tuples
# Python Assignment 1: Data Structures – Strings & Tuples

## 1. Introduction
This assignment covers basic Python concepts using **Strings and Tuples**. It includes string concatenation, indexing, slicing, string methods, tuple creation, concatenation, repetition and accessing tuple elements.

## 2. Tools Used
- Python 3
- Visual Studio Code
- Jupyter Notebook

## 3. String Operations

### A. String Concatenation

**Objective:** Get the user's name as input and concatenate it with the string `"Hello "`.

```python
string1 = "Hello "
name = input("Enter your Name: ")
result = string1 + name
print(result)
```

### B. Concatenate the Welcome Message

```python
string3 = ", welcome to Python Programming"
final_result = result + string3
print(final_result)
```

### C. String Indexing and Slicing

**1. Print the first character**
```python
print(final_result[0])
```

**2. Print the last character**
```python
print(final_result[-1])
```

**3. Print the first five characters**
```python
print(final_result[:5])
```

**4. Print the last eleven characters**
```python
print(final_result[-11:])
```

**5. Print the string in reverse**
```python
print(final_result[::-1])
```

**6. Extract the word "Python"**
```python
print(final_result[24:30])
```

## 4. String Methods

Given string:

```python
strM = "Python beginner tutorial"
print(strM)
```

**A. Convert to uppercase**
```python
print(strM.upper())
```

**B. Convert to lowercase**
```python
print(strM.lower())
```

**C. Capitalize the sentence**
```python
print(strM.capitalize())
```

**D. Count occurrences of the character 't'**
```python
print(strM.count("t"))
```

**E. Replace "Python" with "Machine Learning"**
```python
print(strM.replace("Python", "Machine Learning"))
```

## 5. Tuple Operations

### A. Create Two Tuples

```python
t1 = (10, 20, 30)
t2 = (40, 50, 60)

print(t1)
print(t2)
```

### B. Concatenate the Two Tuples

```python
t_combine = t1 + t2
print(t_combine)
```

### C. Repeat the Elements Three Times

```python
t_combine = t_combine * 3
print(t_combine)
```

### D. Access the Third Element

```python
print(t_combine[2])
```

### E. Access the First Three Elements

```python
print(t_combine[:3])
```

### F. Access the Last Three Elements

```python
print(t_combine[-3:])
```

## 6. Concepts Learned

- String concatenation using the `+` operator.
- String indexing and slicing.
- Reversing a string using `[::-1]`.
- Using built-in string methods such as `upper()`, `lower()`, `capitalize()`, `count()` and `replace()`.
- Creating and concatenating tuples.
- Repeating tuple elements using the `*` operator.
- Accessing tuple elements using indexing and slicing.

## 7. Conclusion

This assignment helped me practise fundamental Python concepts related to strings and tuples. I learned how to manipulate strings, extract specific characters and words, use built-in methods, and perform basic tuple operations.
