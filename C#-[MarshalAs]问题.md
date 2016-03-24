      
    [MarshalAs(UnmanagedType.ByValArray, SizeConst = 11)]什么意思？

    这是一个历史问题，因为C#的数据和C++的数据布局方式有很大的不同，然而如果在P/Invoke和COM Interop当中，又必须要在C#和C++之间传递数据，有的时候CLR或者说.NET能够自动在两种编程语言之间转换数据，有的时候又不行，这时候就需要程序员来帮忙告诉.NET怎样转换数据了。MarshalAs这个属性很难用，很容易出错，用好需要对C#、C++和COM数据的布局方式有一定的了解才能做。MarshalAs属性指示如何在托管代码和非托管代码之间封送数据。
    当MarshalAsAttribute.Value设置为ByValArray时，必须设置SizeConst以指示数组中的元素书。当需要区分字符串类型时，ArraySubType字段可以选择包含数组元素的UnmanagedType。此UnmanagedType只可用于作为结构中的字段的数组。而SizeConst则是指数组中的元素个数。
