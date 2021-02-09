假设：

三个维度 A，B，C
* 维度A有两个值 A1，A2
* 维度B有两个值 B1，B2，B3
* 维度C有两个值 C1，C2，C3，C4

伪代码
```
维度值集合 = [
    [A1,A2],
    [B1,B2,B3],
    [C1,C2,C3,C4]
]
 
matrixSize = 2 * 3 * 4 = 24
dimensionSize = 3
matrix[matrixSize][dimensionSize]
 
step = 1;
 
for( j = dimensionSize - 1; j >= 0; j-- ) {
 
    dimensionValues = 维度值集合[j];
     
    for( i = 0; i < matrixSize; ) {
        foreach( dimensionValue: dimensionValues ) {
            for( x = 0; x < step; x++ ) {
                matrix[i][j] = dimensionValue;
                i++;
            }
        }
    }
 
    step *= dimensionValues.length
}
```
- j = 2，step = 1，dimensionValues = [C1,C2,C3,C4]，dimensionValues.length = 4

||A|B|C|
| ---- | ---- | ---- | ---- |
|1|||C1|
|2|||C2|
|3|||C3|
|4|||C4|
|5|||C1|
|6|||C2|
|7|||C3|
|8|||C4|
|9|||C1|
|10|||C2|
|11|||C3|
|12|||C4|
|13|||C1|
|14|||C2|
|15|||C3|
|16|||C4|
- j = 1，step = 4，dimensionValues = [B1,B2,B3]，dimensionValues.length = 3

- j = 0，step = 12，dimensionValues = [A1,A2]，dimensionValues.length = 2
