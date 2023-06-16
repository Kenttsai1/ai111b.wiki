# 參考同學們的程式碼並理解

``` python

import matplotlib.pyplot as plt
import numpy as np
import random as rd 

# x = np.array([0, 1, 2, 3, 4], dtype=np.float32)
# y = np.array([2, 3, 4, 5, 6], dtype=np.float32)
x = np.array([0, 1, 2, 3, 4], dtype=np.float32)
y = np.array([1.9, 3.1, 3.9, 5.0, 6.2], dtype=np.float32)

def predict(a, xt):  # step 1: Model 
        return a[0]+a[1]*xt

def MSE(a, x, y):  # step 2: 透過 trainging data 來計算差異值 -> 來判定model o 不 ok
        total = 0
        for i in range(len(x)):
                total += (y[i]-predict(a,x[i]))**2
        return total

def loss(p):
        return MSE(p, x, y)

# p = [0.0, 0.0]
# plearn = optimize(loss, p, max_loops=3000, dump_period=1)
def optimize(P):
    # 請修改這個函數，自動找出讓 loss 最小的 p


        # 本程式 是參考 周明初的程式 並作一些調整
        failtime = 0
        SearchTime = 99

        while 1:

                s1 = rd.uniform(-0.5, 0.5)  #randomin 位移0.5~-0,5 來調整parameter 
                s2 = rd.uniform(-0.5, 0.5)

                nextPoint = [P[0]+s1,P[1]+s2]

                if loss(P) < loss(nextPoint): # Loss 的value 比原本的大-> 失敗  
                        failtime +=1
                else : 
                        P =nextPoint 
                        failtime = 0

                if failtime == SearchTime: #代表 已經找不到 更小的 Loss function
                        return P


    # p = [2,1] # 這個值目前是手動填的，請改為自動尋找。(即使改了 x,y 仍然能找到最適合的回歸線)
    # p = [3,2] # 這個值目前是手動填的，請改為自動尋找。(即使改了 x,y 仍然能找到最適合的回歸線)

P=[0,0] #設定初始值
p = optimize(P)

# Plot the graph
y_predicted = list(map(lambda t: p[0]+p[1]*t, x))
print('y_predicted=', y_predicted)
plt.plot(x, y, 'ro', label='Original data')
plt.plot(x, y_predicted, label='Fitted line')
plt.legend()
plt.show()
```