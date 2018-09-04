Welcome to the fcpro2 wiki!
and: {and:[{a: 5}, {a: 6}]}, //(a = 5 AND a=6 )
or: {or：[{a: 5}, {a: 6}]}, // (a = 5 OR a = 6)
gt: {a:{gt:6}}, // > 6
gte: {a:{gte:6}}, // >= 6
lt: {a:{lt:10}}, // < 10
lte: {a:{lte:10}}, // <= 10
ne: {a:{ne:20}}, // != 20
eq: {a:{eq:3}}, // = 3
not:{a:{not:true}}, // IS NOT TRUE
between: {a:{between:[6, 10]}}, // BETWEEN 6 AND 10
notBetween: {a:{notBetween:[11, 15]}}, // NOT BETWEEN 11 AND 15
in: {a:{in:[1, 2]}}, // IN 1, 2]
notIn: {a:{notIn:[1, 2]}}, // NOT IN [1, 2]
like: {a:{like:'%hat'}}, // LIKE '%hat'
notLike: {a:{notLike:'%hat'}} // NOT LIKE '%hat'
String where = "{"
+ "AND:[{enable:'Y'},{apptype:{ne:'COMPONENT'}}] ,"
+ "psize:{in:[20,500,4000]} ,"
+ "OR:[{appmodel:'PRODUCT'},{help:{eq:''}},{And:[{enable:'Y'},{appmodel:'SYSTEM'},{appid:{like:'AA%'}} ]} ] "
+ "}";

举个栗子

enable=? and apptype!=? and PSIZE in (?,?,?) and ( appmodel=? or help=? or (enable=? and appmodel=? and appid like '';select * from system where s=?))