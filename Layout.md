+ A Layout can be imported as follow

> from pylayer.gis.layout import *

> L = Layout()


A Layout can be translated by adding a 3D vector 
importe
> Lt = L + np.array([10,20,3])

A Layout can be scaled by multiplying by a scalar.

> Ls = Lt*4


+ Define the $z_min$ of the layout 
