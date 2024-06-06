Welcome to the mybatis-3 wiki!

## batchUpdate
```xml
<update id="batchUpdate">
        UPDATE spec_item
        SET `index` = CASE
        <foreach collection="list" item="item" index="index">
            WHEN id = #{item.id} THEN #{item.index}
        </foreach>
        END,
        update_time = CASE
        <foreach collection="list" item="item" index="index">
            WHEN id = #{item.id} THEN #{item.updateTime}
        </foreach>
        END,
        update_by = CASE
        <foreach collection="list" item="item" index="index">
            WHEN id = #{item.id} THEN #{item.updateBy}
        </foreach>
        END,
        update_by_no = CASE
        <foreach collection="list" item="item" index="index">
            WHEN id = #{item.id} THEN #{item.updateByNo}
        </foreach>
        END
        WHERE id IN
        <foreach collection="list" index="index" item="item" open="(" separator="," close=")">
            #{item.id}
        </foreach>
    </update>
```

---

## batchInsert
```xml
  insert into emp_role
        (
            emp_no, role_id, app_id
        )
        values
        <foreach collection="list" separator="," item="item">
            (
                #{item.empNo}, #{item.roleId}, #{item.appId}
            )
        </foreach>
```

---

## batchDel
```xml
   <delete id="batchDelByAppId">
        DELETE FROM app_admin
        WHERE admin_no = #{adminNo}
        AND app_id IN
        <foreach collection="list" item="item" open="(" separator="," close=")">
            #{item.appId} 
        </foreach>
    </delete>
```

# 当方法有多个签名时
```java
   List<MaterialPart> getMdjByNameList(
                   @Param("ids") List<String> firsts,
                   @Param("ids2") List<String> seconds,
                   @Param("ids3") List<String> thirds
    );
```

```xml
 <select id="getMdjPartsByFirstAndThirdNameList"
            resultType="com.example.core.baseinfo.bo.MdjPart" >
            SELECT *
            FROM mdj
            WHERE name IN
           <if test="ids != null and ids.size()>0">
               <foreach collection="ids" item="first" open="(" separator="," close=")">
                   #{first}
               </foreach>
           </if>

          <if test="ids2 != null and ids2.size()>0">
            <if test="ids!=null and ids.size()>0">or</if>
                name IN
              <foreach collection="ids2" item="second" open="(" separator="," close=")">
                  #{second}
              </foreach>
          </if>

         <if test="ids3 != null and ids3.size() >0">
               <if test="ids2 !=null and ids2.size()>0">or</if>
                name in
             <foreach collection="ids3" item="third" open="(" separator="," close=")">
                 #{third}
             </foreach>
         </if>
    </select>
```