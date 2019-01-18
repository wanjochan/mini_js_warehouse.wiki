正态累积分布的计算函数，误差小于百万份之一点五时适用，计算期权时足够；

// A&S formula 7.1.26, maximum error < 1.5 × 10-7, @ref https://www.johndcook.com/blog/cpp_phi/
```
var _cdf = (xx) => {
	var x = _abs(xx)/_sqrt(2.0);
	var t = 1.0/(1.0 + 0.3275911*x);
	var y = 1.0 - (((((1.061405429*t + -1.453152027)*t) + 1.421413741)*t + -0.284496736)*t + 0.254829592)*t*_exp(-x*x);
	return 0.5*(1.0 + y*(xx<0?-1:1));
};
```