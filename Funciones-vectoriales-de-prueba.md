```js
const l2DistanceSquared = (vector1, vector2) => {
    if (vector1.length !== vector2.length) {
        throw new Error('Vectors must have the same length');
    }
    return vector1.reduce((sum, value, index) => {
        const diff = value - vector2[index];
        return sum + diff * diff;
    }, 0);
};

const calculateAndSortDistances = (inputVector, vectorObjects, distanceFunction) => {
    return vectorObjects.map((obj) => ({
        ...obj,
        distance: distanceFunction(inputVector, obj.vector)
    }))
    .sort((a, b) => a.distance - b.distance);
    
};

const result = calculateAndSortDistances([1,3], [
 {
 id: 1,
 label: "Estudiante feliz",
 vector: [1,1]
 },
 {
 id:2,
 label:"Estudiante neutral",
 vector: [1,0]
 },
 {
 id:2,
 label:"Independiente neutral",
 vector: [1,0]
 },
],l2DistanceSquared)
console.log('result', result)
```