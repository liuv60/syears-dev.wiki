
### /common/animalsign/list  ##
    接口要求：获取全部生肖信息
    表：ST_AnimalSign 


###/common/city/list/{parentCity}
    接口要求：获取行政区划  
    表：ST_City
    表结构定义如下：
    国家（3位）
    省份（直辖市）（3位）
    地区(市)(3位)
    县（3位）
    乡（4位）
    村（5位）
    
    Contry:国家
    parentCity:上级城市，如果上级城市为国家，则取省份，
    上级城市为省，则取市，类推


###/common/surname/list
    接口要求：获取全部姓氏，按拼音排序
    表:ST_Surname
    接口定义：/common/surname/list

###/person/save
    接口要求：保存个人信息
    表：ST_PersonInfo
    接口定义：
    客户端传回字段，字段名称同数据库表，所有小写
    	PersonID, 后台生成
    	Fullname，传入
    	Surname，传入
    	BeiFen，为空
    	Sex，传入
    	Tel，出啊如
    	LiveCity，传入
    	LiveAddress，传入
    	AncestryCity，传入
    	AncestryAddress，传入
    	SBirth，传入
    	MBirth，计算（不行则为空）
    	IsDie,传入
    	SDieDate，传入
    	MDieDate，计算
    	Age，计算，根据出生日期
    	ShengXiao，计算（不行则为空）
    	Job，传入
    	IsMarry，传入
    说明，如果传入的PersonID=0,则表示新增，len大于1则表示修改
###/person/info/{personID}
    接口要求：获取个人信息

###/person/isdie/{personID}
    接口要求：是否逝者



      






