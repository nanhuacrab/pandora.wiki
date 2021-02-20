假设：

三个维度 A，B，C
* 维度A有两个值 A1，A2
* 维度B有三个值 B1，B2，B3
* 维度C有四个值 C1，C2，C3，C4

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

// 时间复杂度 3 × 24
for( j = dimensionSize - 1; j >= 0; j-- ) { // 第一层的时间复杂度为 3
 
    dimensionValues = 维度值集合[j];
     
    for( i = 0; i < matrixSize; ) { // 第二层及以其下层的总体时间复杂度为 24，因为 i 在内层循环中递增
        foreach( dimensionValue: dimensionValues ) { // 时间复杂度被统计在 第二层
            for( x = 0; x < step; x++ ) { // 时间复杂度被统计在 第二层
                matrix[i][j] = dimensionValue;
                i++; // i 在内层循环中递增
            }
        }
    }
 
    step *= dimensionValues.length
}
```
- j = 2，step = 1，dimensionValues = [C1,C2,C3,C4]，dimensionValues.length = 4，第二层的总体时间复杂度 = 第二层时间复杂度 6 × 第三层时间复杂度 4 × 第四层时间复杂度 1 = 24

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
|17|||C1|
|18|||C2|
|19|||C3|
|20|||C4|
|21|||C1|
|22|||C2|
|23|||C3|
|24|||C4|
- j = 1，step = 4，dimensionValues = [B1,B2,B3]，dimensionValues.length = 3，第二层的总体时间复杂度 = 第二层时间复杂度 2 × 第三层时间复杂度 3 × 第四层时间复杂度 4 = 24

||A|B|C|
| ---- | ---- | ---- | ---- |
|1||B1|C1|
|2||B1|C2|
|3||B1|C3|
|4||B1|C4|
|5||B2|C1|
|6||B2|C2|
|7||B2|C3|
|8||B2|C4|
|9||B3|C1|
|10||B3|C2|
|11||B3|C3|
|12||B3|C4|
|13||B1|C1|
|14||B1|C2|
|15||B1|C3|
|16||B1|C4|
|17||B2|C1|
|18||B2|C2|
|19||B2|C3|
|20||B2|C4|
|21||B3|C1|
|22||B3|C2|
|23||B3|C3|
|24||B3|C4|
- j = 0，step = 12，dimensionValues = [A1,A2]，dimensionValues.length = 2，第二层的总体时间复杂度 = 第二层时间复杂度 1 × 第三层时间复杂度 2 × 第四层时间复杂度 12 = 24

||A|B|C|
| ---- | ---- | ---- | ---- |
|1|A1|B1|C1|
|2|A1|B1|C2|
|3|A1|B1|C3|
|4|A1|B1|C4|
|5|A1|B2|C1|
|6|A1|B2|C2|
|7|A1|B2|C3|
|8|A1|B2|C4|
|9|A1|B3|C1|
|10|A1|B3|C2|
|11|A1|B3|C3|
|12|A1|B3|C4|
|13|A2|B1|C1|
|14|A2|B1|C2|
|15|A2|B1|C3|
|16|A2|B1|C4|
|17|A2|B2|C1|
|18|A2|B2|C2|
|19|A2|B2|C3|
|20|A2|B2|C4|
|21|A2|B3|C1|
|22|A2|B3|C2|
|23|A2|B3|C3|
|24|A2|B3|C4|