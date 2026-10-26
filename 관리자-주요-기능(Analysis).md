## 🛠 Analysis  

### 1. 카테고리별 매출 현황
- 카테고리별 매출 현황을 특정 연도와 월별로 확인 가능하다.

### 💻 Code
<details><summary>AnalysisController.java
</summary>

```java
@RequestMapping("/admin/analysis/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class AdminProductController {
	
	private final AnalysisService analysisService;
	
       	@GetMapping("/orderStats")
	public void getOrderStatus(Model model) {
		
		LocalDate now = LocalDate.now();
		int year = now.getYear();
		int month = now.getMonthValue();
		
		model.addAttribute("year", year); //현재 년도
		model.addAttribute("month", month); //현재 달
	}
	
	@GetMapping("/orderCountChart")
	public void getOrderCountChart(Model model) {
		
		LocalDate now = LocalDate.now();
		int year = now.getYear();
		int month = now.getMonthValue();
		
		model.addAttribute("year", year); //현재 년도
		model.addAttribute("month", month); //현재 달
	}
	
	//1차 카테고리별 월별 매출현황
	@GetMapping("/monthlySalesStatusByTopCategory")
	@ResponseBody
	public List<Map<String, Object>> getMonthlySalesStatusByTopCategory(int year, int month) {
		
		String ord_date = String.format("%s/%s", year, (month < 10 ? "0" + String.valueOf(month) : month));
		log.info("선택일 : " + ord_date);
		
		List<Map<String, Object>> listObjMap = analysisService.monthlySalesStatusByTopCategory(ord_date);
		
		return listObjMap;
	}
	
	//1차 카테고리 월별 주문량
	@GetMapping("/monthlyOrderByTopCategory")
	@ResponseBody
	public List<Map<String, Object>> getMonthlyOrderByTopCategory(int year, int month) {
		
		String ord_date = String.format("%s/%s", year, (month < 10 ? "0" + String.valueOf(month) : month));
		log.info("선택일 : " + ord_date);
		
		List<Map<String, Object>> listObjMap = analysisService.monthlyOrderByTopCategory(ord_date);
		
		return listObjMap;
	}
}
```
</details>
<details><summary>AnalysisMapper.java
</summary>

```java
public interface AnalysisMapper {
	
	List<Map<String, Object>> findDailyOrderStats();
	//카테고리별 월매출 + 판매량
	List<Map<String, Object>> monthlySalesStatusByTopCategory(String ord_date);
	//카테고리별 월 주문량
	List<Map<String, Object>> monthlyOrderByTopCategory(String ord_date);
}
```
</details>
<details><summary>AnalysisService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class AnalysisService {
	
	private final AnalysisMapper AnalysisMapper;
	
	public List<Map<String, Object>> getDailyOrderStats() {
		
		return analysisMapper.findDailyOrderStats();
	}
	
	public List<Map<String, Object>> monthlySalesStatusByTopCategory(String ord_date) {
		
		return analysisMapper.monthlySalesStatusByTopCategory(ord_date);
	}
	
	public List<Map<String, Object>> monthlyOrderByTopCategory(String ord_date) {
		
		return analysisMapper.monthlyOrderByTopCategory(ord_date);
	}
}
```
</details>
<details><summary>AnalysisMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.product.AnalysisMapper">
public List<Map<String, Object>> getDailyOrderStats() {
		
		return analysisMapper.findDailyOrderStats();
	}
	
	public List<Map<String, Object>> monthlySalesStatusByTopCategory(String ord_date) {
		
		return analysisMapper.monthlySalesStatusByTopCategory(ord_date);
	}
	
	public List<Map<String, Object>> monthlyOrderByTopCategory(String ord_date) {
		
		return analysisMapper.monthlyOrderByTopCategory(ord_date);
	}

</mapper>
```
</details>
<details><summary>orderStats.html script
</summary>

```js
<th:block layout:fragment="script">
    <script>
		let myChart = null;
      $(document).ready(function() {
		//let myCt = null;
		
    	chartData();

	
	function chartData() {
		$.ajax({
			url: '/admin/analysis/monthlySalesStatusByTopCategory',
			type: 'get',
			data: {year : $("#year").val(), month : $("#month").val()},
			dataType: 'json',
			success: function(result) {
				
				//자바스크립트 배열
				let labelNames = [];
			    let salesPriceData = [];
				let salesAmountData = [];
				$.each(result, function() {
					labelNames.push(this['PRIMARY_CD']); //카테고리명
					salesPriceData.push(this['SALES_P']); //판매액 합산
					salesAmountData.push(this['SALES_A']); //판매량
				});
				
				/*
				for(let i=0; i<result.length; i++) {

					console.log(result[i].PRIMARY_CD);
					console.log(result[i].SALES_P);
					labelNames.push(result[i].PRIMARY_CD);
					salesPriceData.push(result[i].SALES_P);
				}
				*/
				
				//labelNames = JSON.parse(labelNames);
				//salesPriceData = JSON.parse(salesPriceData);

				console.log("x축: ", labelNames);
				console.log("y축: ", salesPriceData);
				console.log("라인: ", salesAmountData);
				console.error();
			let	myCt = document.getElementById('salesChart');
			    
			myChart = new Chart(myCt, {
				type: 'bar',
				data: {
				  labels: labelNames, //['BAG', 'PANTS', 'SHIRTS', 'SHOES', 'TOP'], 
				  datasets: [
					{
					  label: '판매금액',
					  
					  data: salesPriceData, //[105000, 100000, 135000, 195000, 890600], 
					}
					,
					{
						  label: '판매량',
						  type: 'line',
						  data: salesAmountData,
						  yAxisID: 'linechart'
					}
				  ]
				},
				option: {
					scales: {
						linechart: {
							beginAtZero : true,
							type : 'linear',
							display : true,
							position : 'right'
						}
					}
				}
			  });

				//myChart.destroy();
				
			}
		});
	};

	// 날짜 검색 id="selectSearch"
	$("#selectSearch").on("click", function() {
		console.log("날짜검색");
		if (myChart !== undefined) myChart.destroy();
		//myChart.destroy();
		chartData();
	});

	
	
        
  }); // ready event end
  
	

    </script>

    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/ef6f2cb8-5afa-4acd-ba5f-630dda36020a" width="80%" height="80%"></p>
</details>

### 2. 카테고리별 주문 현황
- 카테고리별 주문수를 특정 연도와 월별로 확인 가능하다.

### 💻 Code
<details><summary>AnalysisController.java
</summary>

```java
@RequestMapping("/admin/analysis/*")
@Slf4j
@RequiredArgsConstructor
@Controller
public class AdminProductController {
	
	private final AnalysisService analysisService;
	
       	@GetMapping("/orderStats")
	public void getOrderStatus(Model model) {
		
		LocalDate now = LocalDate.now();
		int year = now.getYear();
		int month = now.getMonthValue();
		
		model.addAttribute("year", year); //현재 년도
		model.addAttribute("month", month); //현재 달
	}
	
	@GetMapping("/orderCountChart")
	public void getOrderCountChart(Model model) {
		
		LocalDate now = LocalDate.now();
		int year = now.getYear();
		int month = now.getMonthValue();
		
		model.addAttribute("year", year); //현재 년도
		model.addAttribute("month", month); //현재 달
	}
	
	//1차 카테고리별 월별 매출현황
	@GetMapping("/monthlySalesStatusByTopCategory")
	@ResponseBody
	public List<Map<String, Object>> getMonthlySalesStatusByTopCategory(int year, int month) {
		
		String ord_date = String.format("%s/%s", year, (month < 10 ? "0" + String.valueOf(month) : month));
		log.info("선택일 : " + ord_date);
		
		List<Map<String, Object>> listObjMap = analysisService.monthlySalesStatusByTopCategory(ord_date);
		
		return listObjMap;
	}
	
	//1차 카테고리 월별 주문량
	@GetMapping("/monthlyOrderByTopCategory")
	@ResponseBody
	public List<Map<String, Object>> getMonthlyOrderByTopCategory(int year, int month) {
		
		String ord_date = String.format("%s/%s", year, (month < 10 ? "0" + String.valueOf(month) : month));
		log.info("선택일 : " + ord_date);
		
		List<Map<String, Object>> listObjMap = analysisService.monthlyOrderByTopCategory(ord_date);
		
		return listObjMap;
	}
}
```
</details>
<details><summary>AnalysisMapper.java
</summary>

```java
public interface AnalysisMapper {
	
	List<Map<String, Object>> findDailyOrderStats();
	//카테고리별 월매출 + 판매량
	List<Map<String, Object>> monthlySalesStatusByTopCategory(String ord_date);
	//카테고리별 월 주문량
	List<Map<String, Object>> monthlyOrderByTopCategory(String ord_date);
}
```
</details>
<details><summary>AnalysisService.java
</summary>

```java
@RequiredArgsConstructor
@Service
public class AnalysisService {
	
	private final AnalysisMapper AnalysisMapper;
	
	public List<Map<String, Object>> getDailyOrderStats() {
		
		return analysisMapper.findDailyOrderStats();
	}
	
	public List<Map<String, Object>> monthlySalesStatusByTopCategory(String ord_date) {
		
		return analysisMapper.monthlySalesStatusByTopCategory(ord_date);
	}
	
	public List<Map<String, Object>> monthlyOrderByTopCategory(String ord_date) {
		
		return analysisMapper.monthlyOrderByTopCategory(ord_date);
	}
}
```
</details>
<details><summary>AnalysisMapper.xml
</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.food.basic.admin.product.AnalysisMapper">
public List<Map<String, Object>> getDailyOrderStats() {
		
		return analysisMapper.findDailyOrderStats();
	}
	
	public List<Map<String, Object>> monthlySalesStatusByTopCategory(String ord_date) {
		
		return analysisMapper.monthlySalesStatusByTopCategory(ord_date);
	}
	
	public List<Map<String, Object>> monthlyOrderByTopCategory(String ord_date) {
		
		return analysisMapper.monthlyOrderByTopCategory(ord_date);
	}

</mapper>
```
</details>
<details><summary>orderCountChart.html script
</summary>

```js
<th:block layout:fragment="script">
    <script>
		let myChart = null;
      $(document).ready(function() {
		//let myCt = null;
		
    	chartData();

	// 주문상품 개별삭제
	function chartData() {
		$.ajax({
			url: '/admin/analysis/monthlyOrderByTopCategory',
			type: 'get',
			data: {year : $("#year").val(), month: $("#month").val()},
			dataType: 'json',
			success: function(result) {
				
				//자바스크립트 배열
				let labelNames = [];
			    let salesCountData = [];

				$.each(result, function() {
					labelNames.push(this['PRIMARY_CD']); //카테고리명
					salesCountData.push(this['SALES_COUNT']); //주문수
				});
				
				/*
				for(let i=0; i<result.length; i++) {

					console.log(result[i].PRIMARY_CD);
					console.log(result[i].SALES_P);
					labelNames.push(result[i].PRIMARY_CD);
					salesPriceData.push(result[i].SALES_P);
				}
				*/
				
				//labelNames = JSON.parse(labelNames);
				//salesPriceData = JSON.parse(salesPriceData);

				console.log("x축: ", labelNames);
				console.log("y축: ", salesCountData);
				
			let	myCt = document.getElementById('salesChart');
			    
			myChart = new Chart(myCt, {
				type: 'bar',
				data: {
				  labels: labelNames, //['BAG', 'PANTS', 'SHIRTS', 'SHOES', 'TOP'], 
				  datasets: [
					{
					  label: '주문수',
					  
					  data: salesCountData, //[105000, 100000, 135000, 195000, 890600], 
					}
				  ]
				},
			  });

				//myChart.destroy();
				
			}
		});
	};

	// 날짜 검색 id="selectSearch"
	$("#selectSearch").on("click", function() {
		console.log("날짜검색");
		if (myChart !== undefined) myChart.destroy();
		//myChart.destroy();
		chartData();
	});

	
	
        
  }); // ready event end
  
	

    </script>

    </th:block>
```
</details>


### 📺 View

<details><summary>Image
</summary>

<p><img src="https://github.com/user-attachments/assets/e13030f1-fde8-418d-a23a-8794047ef58f" width="80%" height="80%"></p>
</details>
