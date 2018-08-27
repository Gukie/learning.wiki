## refer
- https://yeasy.gitbooks.io/blockchain_guide/content/crypto/hash.html
- http://www.cnblogs.com/leoo2sk/archive/2010/10/01/hash-and-encrypt.html

## Hash算法
用途：
1. 将长的二进制转化为一个较短的二进制值进行存储，这个可以用于校验文件是否损坏，比如下载软件的时候，可以对下载下来的文件sum的校验
2. 可以将明文转为较难被破解的Hash值存取起来； 如果加点 ‘Salt’，被攻破的难度系数将更加高

### 一个优秀的Hash算法的特征：
- 正向快速：给定明文和 Hash 算法，在有限时间和有限资源内能计算得到 Hash 值；
- 逆向困难：给定（若干）Hash 值，在有限时间内很难（基本不可能）逆推出明文；
- 输入敏感：原始输入信息发生任何改变，新产生的 Hash 值都应该出现很大不同；
- 冲突避免：很难找到两段内容不同的明文，使得它们的 Hash 值一致（发生碰撞）。

## 常见的Hash算法
- MD4，MD5 MD(Message Digest)； 
- SHA-1， SHA-2 （SHA： Secure Hash Algorithm）
