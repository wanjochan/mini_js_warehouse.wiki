Black-Scholes-Merton 是广为接受的期权定价公式。以下是本人浓缩的 JS计算公式。参数的意义可见百科。
```
var BlackScholesMerton = (C1P0,K,S,T,r1,r2,d) => {
	if(T<0)T=0;
	var d1 = (_log(K/S)+((r1-r2)+d*d/2)*T)/(d*_sqrt(T));
	var d2 = (_log(K/S)-((r2-r1)+d*d/2)*T)/(d*_sqrt(T));
	var n = (C1P0==1 || C1P0=='c') ? 1:-1;
	return n*(K*_exp(-r2*T)*_cdf(n*d1)-S*_exp(-r1*T)*_cdf(n*d2))
}
```

#

另，可以用这个公式配合现有市场报价进行拟合反推庄家所用的三个参数值；