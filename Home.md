##Variable / expression output

Example:

    ${user.name}。

Description:

   The expression value automatically encoding html/xml special characters base on HTML/XML semantic context and safety output.



##Conditional Tag
Example:

    <c:if test="${index == 0}">first index</c:if>
    <c:else test="${index != end}">index:${index}</c:else>
    <c:else>end index</c:else>

##Loop Tag
Example:

    <c:for var="item" list="${list}">
        ${for.index}:${item}.
    </c:for>
    <c:else>no record available!!</c:else>

##Variable Dec

###via value expression

    <c:var name="myName" value="${user.name}" />

### via child nodes

    <c:var name="myName" >
        ${user.firstName} ${user.lastName}
    </c:var>

## Function Dec

Example:

    <!-- function dec -->
    <c:def name="genRow(user)">
        <tr>
            <td>${user.name}</td>
            <td>${user.city}</td>
        </tr>
    </c:def>
    <!-- function usage -->
    <table>
        <c:for var="user" list="${users}">
            $!{genRow(user)}
        </c:for>
    </table>
    

## file include
Example1 (Full file include)
    
    <c:include path="test.tpl"/>

Example2 (partly file include use css3)

    <c:include path="test.tpl" selector="h2,p,*[id='content']"/>

