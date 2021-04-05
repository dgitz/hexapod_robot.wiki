# Geometry Description
![](https://www.dropbox.com/s/q8wwa17fl3p20a3/LegGeometryYZPlane.png?raw=1)
![](https://www.dropbox.com/s/pgx30zz39t074y3/LegGeometryXYPlane.png?raw=1)
# Derivation
## Forward Kinematics
Calculate the Position of the Femur Joint.\
![f_Pfemur]\
Calculate the Position of the Tibia Joint\
![f_Ptibia]\
Calculate the Position of the Foot\
![f_Pfoot]

## Inverse Kinematics
Calculate the distance from the Femur Joint to the desired end location, projected on the ground.\
![f_L1]\
Calculate the distance from the Femur Joint to the desired end location in 3D Space.  NOTE: If this value is Larger than the length of the Femur Link + the length of the Tibia Link, this desired end location is not feasible.\
![f_L2]\
Calculate the angle from the Coaxa Link to this virtual link.\
![f_alpha]\
Calculate the angle from the Femur Link to this virtual link.  NOTE: It is assumed that this angle is always ABOVE the virtual link.\
![f_alpha2]\
Calculate the angle from Coaxa Link to the Femur Link.\
![f_gamma_femur]\
Calculate the angle from the Femur Link to the Tibia Link.\
![f_gamma_tibia]\
Calculate the angle from the origin to the Coaxa Link.\
![f_gamma_coaxa]

[f_Pfemur]: http://chart.apis.google.com/chart?cht=tx&chl=P_{Femur}=P_{Coaxa}%2BL_{Coaxa}\begin{bmatrix}sin(\gamma_{coaxa})%5C%5Ccos(\gamma_{coaxa})%5C%5C0\end{bmatrix}
[f_Ptibia]: http://chart.apis.google.com/chart?cht=tx&chl=P_{Tibia}=P_{Femur}%2BL_{Femur}\begin{bmatrix}sin(\gamma_{coaxa})sin(\gamma_{femur})%5C%5Ccos(\gamma_{coaxa})cos(\gamma_{femur})%5C%5Csin(\gamma_{femur})\end{bmatrix}
[f_Pfoot]: http://chart.apis.google.com/chart?cht=tx&chl=P_{Foot}=P_{Tibia}%2BL_{Tibia}\begin{bmatrix}sin(\gamma_{coaxa})cos(\gamma_{femur}%2B\gamma_{tibia})%5C%5Ccos(\gamma_{coaxa})cos(\gamma_{femur}%2B\gamma_{tibia})%5C%5Csin(\gamma_{femur}%2B\gamma_{tibia})\end{bmatrix}

[f_L1]: http://chart.apis.google.com/chart?cht=tx&chl=L_1=\sqrt{x_1^2%2By_1^2}-L_{Coaxa}
[f_L2]: http://chart.apis.google.com/chart?cht=tx&chl=L_2=\sqrt{L_1^2%2B(z-z_1)^2}
[f_alpha]: http://chart.apis.google.com/chart?cht=tx&chl=\alpha=-atan(\frac{z-z_1}{L_1})
[f_alpha2]: http://chart.apis.google.com/chart?cht=tx&chl=\alpha_2=-cos^{-1}(\frac{L_{Tibia}^2-L_{Femur}^2-L_2^2}{-2L_{Femur}L_{Tibia}})
[f_gamma_femur]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma_{femur}=\alpha-\alpha_2
[f_gamma_tibia]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma_{tibia}=cos^{-1}(\frac{L_2^2-L_{Femur}^2-L_{Tibia}^2}{-2L_{Femur}L_{Tibia}})-\pi
[f_gamma_coaxa]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma_{coaxa}=tan^{-1}(\frac{y}{x})