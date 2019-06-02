1. AS-IS 기존 API 코드
위의 코드는 REST API 에 대하여 CURD 에 대하여 작성한 내용이다.
이 코드를 보다 더 깔끔하게 만들어 보고자 한다.
<pre><code>
@Controller
@RequestMapping(value="/userinfo")
public class UserInfoController {

	@Autowired
	UserInfoService userInfoService;
	
	@RequestMapping(value="/all", method=RequestMethod.GET)
	@ResponseBody
	public List<Map<String, Object>> selectAll(){
		return userInfoService.selectAll();
	}
	
	@RequestMapping(value="/all", method=RequestMethod.POST)
	@ResponseBody
	public Map<String, Object> insertAll(@RequestBody List<Map<String, Object>> params){
		Map<String, Object> map = new HashMap<String, Object>();
		map.put("count", userInfoService.insertList(params));
		return map;
	}
	
	@RequestMapping(value="/all", method=RequestMethod.PUT)
	@ResponseBody
	public Map<String, Object> updateAll(@RequestBody List<Map<String, Object>> params){
		Map<String, Object> map = new HashMap<String, Object>();
		map.put("count", userInfoService.updateList(params));
		return map;
	}
	
	@RequestMapping(value="/all", method=RequestMethod.DELETE)
	@ResponseBody
	public Map<String, Object> deleteAll(@RequestBody List<Map<String, Object>> params){
		Map<String, Object> map = new HashMap<String, Object>();
		map.put("count", userInfoService.deleteList(params));
		return map;
	}
}
</code></pre>
