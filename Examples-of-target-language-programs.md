Fibonacci implementation:
```
routine fib(n: integer) : integer is
    var num1 : integer
    num1 := 0

    var num2 is 1
    var nextNum : integer := num1
    
    for i in 1..(n - 1) loop
        nextNum := num1 + num2
        num1 := num2;
        num2 := nextNum;
    end

    return nextNum
end
```

Gcd implementation:
```
routine gcd(n1 : integer, n2 : integer) : integer is
    var n_1 is n1
    var n_2 is n2

    while n_1 /= n_2 loop
        if n_1 > n_2 then
            n_1 := n_1 - n_2
        else
            n_2 := n_2 - n_1
        end
    end

    return n_1
end
```

Factorial implementation:
```
routine fact(n: integer) : integer is
    if n >= 1 then
        return n * fact(n - 1)
    else
        return 1
    end
end
```

Avg value in array:
```
routine main() : real is 
    var arr : array [5] integer
    arr[1] = 1
    arr[2] = 2
    arr[3] = 3
    arr[4] = 4
    arr[5] = 5

    return avg(arr)
end

routine avg(arr : array[] integer) : real is
    var sum : integer is 0

    for i in 1..(arr.size) loop
        sum := sum + arr[i]
    end

    return sum / arr.size
end
```

Custom type example:
```
type AdderResult is record 
    var sum : boolean
    var c_out : boolean
end

routine fullAdder(a : boolean, b : boolean, c_in: boolean) : AdderResult is
    var sum is c_in xor a xor b
    var c_out is (a and b) or (b and c_in) or (a and c_in)

    var result: AdderResult
    result.sum := sum
    result.c_out := c_out

    return result
end

routine main() : AdderResult is 
    return fullAdder(1, 0, 1)
end
```

Max/min values in array:
```
routine min(arr : array[] integer) : integer is
    var current is arr[1]
    
    for i in 2..(arr.size) loop
        if arr[i] < current then
            current := arr[i]
        end
    end
end

routine max(arr : array[] integer) : integer is
    var current is arr[1]
    
    for i in 2..(arr.size) loop
        if arr[i] > current then
            current := arr[i]
        end
    end
end

routine main() : integer is
    var arr : array [5] integer
    arr[1] := 1
    arr[2] := 2
    arr[3] := 3
    arr[4] := 4
    arr[5] := 5

    return max(arr) + min(arr)
end
```

Find count of value N in array:
```
routine min(arr : array[] integer) : integer is
    var current is arr[1]
    
    for i in 2..(arr.size) loop
        if arr[i] < current then
            current := arr[i]
        end
    end
end

routine max(arr : array[] integer) : integer is
    var current is arr[1]
    
    for i in 2..(arr.size) loop
        if arr[i] > current then
            current := arr[i]
        end
    end
end

routine main() : integer is
    var arr : array [5] integer
    arr[1] := 1
    arr[2] := 2
    arr[3] := 3
    arr[4] := 4
    arr[5] := 5

    return max(arr) + min(arr)
end
```

Find index of value in array:
```
routine firstIndex(elem : integer, arr : array[] integer) : integer is    
    for i in 1..(arr.size) loop
        if arr[i] = elem then
            return i
        end
    end
    
    return -1
end

routine lastIndex(elem : integer, arr : array[] integer) : integer is    
    for i in reverse 1..(arr.size) loop
        if arr[i] = elem then
            return i
        end
    end
    
    return -1
end

routine main() : integer is
    var arr : array [5] integer
    arr[1] := 1
    arr[2] := 2
    arr[3] := 1
    arr[4] := 3
    arr[5] := 1

    return firstIndex(arr, 2) + lastIndex(arr, 3)
end
```


Graph implementation:
```
type TreeNode is record
    var value : real
    var key : integer
    var children : array [2] TreeNode
end

type MayBeNode is record
    var hasValue : bool
    var node : TreeNode
end

routine findNodeByKey(root : TreeNode, key : integer) : MayBeNode is
    if root.key = key then
        var res is MayBeNode
        res.hasValue = true
        res.node = root

        return res
    end

    if root.children[1] != uninitialized then
        var leftResult := findNodeByKey(root.children[1], key)

        if leftResult.hasValue then
            return leftResult
        end
    end

    if root.children[2] != uninitialized then
        return findNodeByKey(root.children[2], key)
    end

    var nothingNode : MayBeNode
    nothingNode.hasValue := false

    return nothingNode
end

routine main() : integer is
    var root : TreeNode
    root.key := 0
    root.value := 0.0

    var node1 : TreeNode
    node1.key := 1
    node1.value := 1.1

    var node2 : TreeNode
    node2.key := 2
    node2.value := 2.2

    var node3 : TreeNode
    node3.key := 3
    node3.value := 3.3

    var node4 : TreeNode
    node4.key := 4
    node4.value := 4.4

    var node5 : TreeNode
    node5.key := 5
    node5.value := 5.5

    root.children[1] := node1
    root.children[2] := node2

    node1.children[1] := node3
    node1.children[2] := node4

    node3.children[1] := node5

    var result1 is findNodeByKey(root, 5) // node5
    var result2 is findNodeByKey(root, 4) // node4
    var result3 is findNodeByKey(root, 3) // node3
    var result4 is findNodeByKey(root, 2) // node2
    var result5 is findNodeByKey(root, 1) // node1
    var result6 is findNodeByKey(root, 0) // root

    return result1.node.value + result2.node.value + result3.node.value + result4.node.value + result5.node.value + result6.node.value 
end
```

"Predicate" array check:
```
routine any(arr : array [] bool) : bool is
    for i in 1..(arr.size) loop
        if arr[i] = true
            return true
        end
    end

    return false
end

routine all(arr : array [] bool) : bool is
    for i in 1..(arr.size) loop
        if arr[i] = false
            return false
        end
    end

    return true
end

record main() : bool is 
    var arrayFullOfTrues : array [5] bool
    arr1[1] := true
    arr1[2] := true
    arr1[3] := true
    arr1[4] := true
    arr1[5] := true

    var arrayFullOfFalses : array [5] bool
    arr1[1] := false
    arr1[2] := false
    arr1[3] := false
    arr1[4] := false
    arr1[5] := false

    var arrayWithOneTrue : array [5] bool
    arr1[1] := false
    arr1[2] := false
    arr1[3] := true
    arr1[4] := false
    arr1[5] := false

    var arrayWithOneFalse : array [5] bool
    arr1[1] := true
    arr1[2] := true
    arr1[3] := false
    arr1[4] := true
    arr1[5] := true

    var tmpArray : array[4] bool
    tmpArray[1] := all(arrayFullOfTrues)
    tmpArray[2] := not any(arrayFullOfFalses)
    tmpArray[3] := any(arrayWithOneTrue)
    tmpArray[4] := not all(arrayWithOneFalse)

    return all(tmpArray) // true
end
```
