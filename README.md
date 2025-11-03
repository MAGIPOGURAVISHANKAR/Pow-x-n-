# Pow-x-n-
class Solution:  def myPow(self,x,n):   def f(x,n):    if n==0:return 1    h=f(x,n//2)    return h*h if n%2==0 else h*h*x   if n&lt;0:x=1/x;n=-n   return f(x,n)
