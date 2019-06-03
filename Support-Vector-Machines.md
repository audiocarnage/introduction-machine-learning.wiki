## Regression

### Workflow
1. collect training set
2. choose kernel
3. form correlation matrix
4. train -> get contraction coeffs
5. use coeffs, create estimator

### Code
```
from sklearn.svm import SVR
regressor = SVR(kernel='rbf')
```
rbf: Gaussian kernel

