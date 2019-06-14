代码如下：

dao:

`int itemDelete(@Param("idList")String[] idList);`

Mybatis:

`<delete id="itemDelete">

    delete from item

    where id in

    <foreach collection="array" index="index" item="item" open="(" separator="," close=")">

        #{item}

    </foreach>

  </delete>
`

出现这个错误原因:

网上查询了很多资料，说是当传的是一个参数（数组类型），collection="array",这样写是没问题的。

尽管我们传递过来的是@Param("idList")String[] idList，一个String型数组，但是错误提示中传参是[idList, param1]，证明mybatis自动组装了一个param1在数组中。而我们也不需要太过纠结为什么会多出一个param1（也就是因为纠结这个浪费了我很多时间），我们从错误结果出发。

由于存在两个或多个参数时，mybatis不知道参数的对应位置，所以会报错Parameter 'array' not found，而且事实上传递的参数也没有array，所以这里我们选择idList，将collection设值成idList，我们指明去遍历这个参数，成功解决问题。dao层未修改，修改后的mybatis语句如下：

`<delete id="itemDelete">

    delete from item

    where id in

    <foreach collection="idList" index="index" item="item" open="(" separator="," close=")">

        #{item}

    </foreach>

  </delete>
`