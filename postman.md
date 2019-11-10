集合里面还可以放集合

View ----  show postman console  ,show devtools

postman console

确保返回内容中包含某个字符串
pm.test("Body matches string", function () {
    pm.expect(pm.response.text()).to.include("string_you_want_to_search");
});
Csv文件
Log.response查所有的response
