The CompactPCISerial_EEM_Adapter is used to extend existing EEM modules with IDC connectivity to adopt to Compact PCI Serial backplane.

The adapter attached to EEM module
![](https://user-images.githubusercontent.com/4325054/61183975-6db5d500-a648-11e9-956c-010fab4c545c.png)

Complete module with CPCIS adapter and shield

![](https://user-images.githubusercontent.com/4325054/84835690-6f480400-b034-11ea-819a-6c4bb75ab3b2.jpg)

# Compatibility matrix

### :exclamation: **CPCIs controllers and peripherals are not compatible neither with DIOT nor with Sinara!** :exclamation: 

|                   | DIOT Backplane | DIOT Peripheral | Sinara Peripheral |
|:-----------------:|:--------------:|:---------------:|:-----------------:|
| DIOT Backplane    | :heavy_minus_sign:              |                 |                   |
| DIOT Peripheral   | :heavy_check_mark:              | :heavy_minus_sign:               |                   |
| Sinara Peripheral | :heavy_check_mark:              | :heavy_minus_sign:               | :heavy_minus_sign:                 |
| DIOT Controller   | :heavy_check_mark:              | :heavy_check_mark:               | :heavy_check_mark:                 |
| Kasli Controller  | :heavy_check_mark:              |  :grey_question:               | :heavy_check_mark:                 |

Legend:

* :heavy_check_mark: - compatible configuration
* :heavy_minus_sign: - irrelevant configuration
* :grey_question: - may be incompatible (although may work in some cases, to some extent

Legend:

* :heavy_check_mark: - compatible configuration
* :heavy_minus_sign: - irrelevant configuration
* :grey_question: - may be incompatible (although may work in some cases, to some extent