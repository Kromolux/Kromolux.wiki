How to read userinput?

```bash
read x
```
How to calculate with numbers?
```bash
#!/bin/bash
read x;
read y;

echo $(($x + $y))
echo $(($x - $y))
echo $(($x * $y))
echo $(($x / $y))

```

How to compare userinput variables?
```bash
#!/bin/bash
read X;
read Y;

if [ $X -lt $Y ]; then
    echo "X is less than Y"
elif [ $X -gt $Y ]; then
    echo "X is greater than Y"
else
    echo "X is equal to Y"
fi

```

How to loop?
```bash
#!/bin/bash
for ((i = 1; i <= 50; ++i ))
do
    echo $i
done
```