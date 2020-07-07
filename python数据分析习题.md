第一题： 生成多个随机数，并升序排列

import numpy as np
s=np.random.randint(1,100,size=10)
print(sorted(s))
print(sorted(s,reverse=True))

python数组排序用python内置的sorted函数就可以实现
sorted()函数中的reverse参数为True时就是逆序排序

