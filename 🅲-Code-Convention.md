# <img width="60" alt="image" src="https://i.imgur.com/UEWMLyM.png"> liveOn

## 🛠 Developement Environment

|Environment|Version|
|:-:|:-:|
|Swift|5.7|
|Xcode|13.4.1|
|iOS Deployment Target|15.0|

<br>
<br>


## 🐈‍⬛ Git

### 1️⃣ Git branching Strategy

- main (main branch)
    - develop (dev branch)
        - feature (feature branch)

- Branch
    - main
    - develop
    - feature (feature/16-calendar-view)
    - fix (fix/login)

- 방법
    - 1. Pull the **develop** branch of the main
    - 2. Make a **feature** branch in the Local area
    - 3. Developed by **feature** branch
    - 4. Push the **feature** from Local to develop
    - 5. Send a pull request from the develop's **feature** to the main's **develop**
    - 6. In main **develop**, resolve conflict and merge
    - 7. Fetch and rebase main **develop** from Local **develop**

<br>

### 2️⃣ Commit convention

|Tag|For|
|:-:|:-:|
|[Feat]|develop feature|
|[Fix]|fix bug|
|[Docs]|modify document|
|[Refactor]|code refactoring|
|[Test]|test code|
|[Comment]|add comment|
|[Setting]|change project settings|

<br>

- Commit message in Korean
- Write issue
    - ex) [Feat] 커뮤니티 화면 UI 작성

<br>

### 3️⃣ gitignore

- .DS_Store
- xcuserdata/

<br>
<br>

## ⌨️ Code convention

- Variable Name
    - lowerCamelCase

- Function Name
    - lowerCamelCase

- Abbreviations must be capitalized
    - ex) url (x), URL (O)
    - When an abbreviation begins, it is written in lowercase, otherwise it is always written in uppercase
 
- Struct, Class
    - Name should be UpperCamelCased
    - All explicit self

- if, if else

```swift
if {

} else {

}
```
 

<br>
<br>