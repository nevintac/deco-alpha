# Deco 编程语言 alpha版本 
# 实现过程
- - -
## 第一部分：词法分析器（Lexer/__Lex__ical Analyz__er__)
### 词法分析器的作用是将源代码拆分成若干个记号（_token_)
### Token的分类：
####     1.标识符（_Identifier_ 源码内为 _IDENT_)
           处理（检查合法性）规则：
           （1）首字符为a-z A-Z _
           （2）后续字符只能为字母，数字或下划线
####     2.关键字（_Keyword_ KWORD)
           关键字表（按照英语首字母顺序排列）：
           and bool break byte case catch char class const continue 
           default do double else elsif enum false float for function
           if import input int long new new not or private protected
           public return require short static string struct switch
           this throw true try void while writeline
           
           
           
           



