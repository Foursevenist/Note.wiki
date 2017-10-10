这个是最开始用的方法，就是通过对比每个点的Y属性来得到点。
```c#
//建个PointCollection，知道有几个点
IPointCollection linePointCollection = Line as IPointCollection;
int linePointCount = linePointCollection.PointCount;

IPoint linePointStart = linePointCollection.get_Point(0);//起点
IPoint linePointEnd = linePointCollection.get_Point(linePointCount - 1);//终点
IPoint linePointMinY = linePointStart;

for (int i = 0; i < linePointCount; i++)
{
      //对比Y属性
      if (linePointMinY.Y > linePointCollection.get_Point(i).Y)
      linePointMinY = linePointCollection.get_Point(i);
}
```

这是在网上发现的一个函数，他是将Y存进数组，对数组直接排序。
  ```c#
public double getMinYandMaxY(IPolyline theline,int N)
{
            
      IPointCollection pPointCollection;
      pPointCollection = theline as IPointCollection;

      int n = pPointCollection.PointCount;
      double[] coordY = new double[n];
        
      for (int i = 0; i < n; i++)
      {
          IPoint point = pPointCollection.get_Point(i);
          coordY[i] = point.Y;
      }
      //对数组进行从小到大排序
      System.Array.Sort(coordY);

      double Ycoord;
      if (N == 0) Ycoord = coordY[0];
      else Ycoord = coordY[n - 1];
      return Ycoord;
}
  ```
虽然不知道两种效率如何，但是存进数组以后，就不能再得知maxY所在点的X坐标了，他是多对多，最起码是一对多的关系，所以不实用。