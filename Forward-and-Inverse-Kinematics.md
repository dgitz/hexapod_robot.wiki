# Geometry Description

# Derivation

## Inverse Kinematics
![f1]\
![f2]\
![f3]\
![f4]\
![f5]\
![f6]\
![f7]


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=L_1=\sqrt{x_1^2%2By_1^2}-L_{Coaxa}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=L_2=\sqrt{L_1^2%2B(z-z_1)^2}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\alpha=-atan(\frac{z-z_1}{L_1})
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\alpha_2=-cos^{-1}(\frac{L_{Tibia}^2-L_{Femur}^2-L_2^2}{-2L_{Femur}L_{Tibia}})
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma_{femur}=\alpha-\alpha_2
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma_{tibia}=cos^{-1}(\frac{L_2^2-L_{Femur}^2-L_{Tibia}^2}{-2L_{Femur}L_{Tibia}})-\pi
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma_{coaxa}=tan^{-1}(\frac{y}{x})