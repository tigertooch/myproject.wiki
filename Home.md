package com.tuling.designpattern.singleton;

import java.util.*;
import java.util.stream.Collectors;

public class Test {
    public Test(){};
    public Test(Date paymentDate, String getPaymentDateDisplay, String paymentMethodClassificationCode, String paymentMethodClassificationDisplay, String deliveryMethodGroupId, String clientCode, String clientDisplay, Date salesDate, String salesDateDisplay, String salesClassificationCode, String salesClassificationDisplay, String orderCode, String sapOrderNumber, double listPrice, String listPriceDisplay, double salesPrice, String salesPriceDisplay, Date registeredDateTime, String sapOrderType, String sapOrderTypeDisplay, Integer sapOrderSort, String returnCode, String returnCodeDisplay) {
        this.paymentDate = paymentDate;
        this.getPaymentDateDisplay = getPaymentDateDisplay;
        this.paymentMethodClassificationCode = paymentMethodClassificationCode;
        this.paymentMethodClassificationDisplay = paymentMethodClassificationDisplay;
        this.deliveryMethodGroupId = deliveryMethodGroupId;
        this.clientCode = clientCode;
        this.clientDisplay = clientDisplay;
        this.salesDate = salesDate;
        this.salesDateDisplay = salesDateDisplay;
        this.salesClassificationCode = salesClassificationCode;
        this.salesClassificationDisplay = salesClassificationDisplay;
        this.orderCode = orderCode;
        this.sapOrderNumber = sapOrderNumber;
        this.listPrice = listPrice;
        this.listPriceDisplay = listPriceDisplay;
        this.salesPrice = salesPrice;
        this.salesPriceDisplay = salesPriceDisplay;
        this.registeredDateTime = registeredDateTime;
        this.sapOrderType = sapOrderType;
        this.sapOrderTypeDisplay = sapOrderTypeDisplay;
        this.sapOrderSort = sapOrderSort;
        this.returnCode = returnCode;
        this.returnCodeDisplay = returnCodeDisplay;
    }

    public Date getPaymentDate() {
        return paymentDate;
    }

    public void setPaymentDate(Date paymentDate) {
        this.paymentDate = paymentDate;
    }

    public String getGetPaymentDateDisplay() {
        return getPaymentDateDisplay;
    }

    public void setGetPaymentDateDisplay(String getPaymentDateDisplay) {
        this.getPaymentDateDisplay = getPaymentDateDisplay;
    }

    public String getPaymentMethodClassificationCode() {
        return paymentMethodClassificationCode;
    }

    public void setPaymentMethodClassificationCode(String paymentMethodClassificationCode) {
        this.paymentMethodClassificationCode = paymentMethodClassificationCode;
    }

    public String getPaymentMethodClassificationDisplay() {
        return paymentMethodClassificationDisplay;
    }

    public void setPaymentMethodClassificationDisplay(String paymentMethodClassificationDisplay) {
        this.paymentMethodClassificationDisplay = paymentMethodClassificationDisplay;
    }

    public String getDeliveryMethodGroupId() {
        return deliveryMethodGroupId;
    }

    public void setDeliveryMethodGroupId(String deliveryMethodGroupId) {
        this.deliveryMethodGroupId = deliveryMethodGroupId;
    }

    public String getClientCode() {
        return clientCode;
    }

    public void setClientCode(String clientCode) {
        this.clientCode = clientCode;
    }

    public String getClientDisplay() {
        return clientDisplay;
    }

    public void setClientDisplay(String clientDisplay) {
        this.clientDisplay = clientDisplay;
    }

    public Date getSalesDate() {
        return salesDate;
    }

    public void setSalesDate(Date salesDate) {
        this.salesDate = salesDate;
    }

    public String getSalesDateDisplay() {
        return salesDateDisplay;
    }

    public void setSalesDateDisplay(String salesDateDisplay) {
        this.salesDateDisplay = salesDateDisplay;
    }

    public String getSalesClassificationCode() {
        return salesClassificationCode;
    }

    public void setSalesClassificationCode(String salesClassificationCode) {
        this.salesClassificationCode = salesClassificationCode;
    }

    public String getSalesClassificationDisplay() {
        return salesClassificationDisplay;
    }

    public void setSalesClassificationDisplay(String salesClassificationDisplay) {
        this.salesClassificationDisplay = salesClassificationDisplay;
    }

    public String getOrderCode() {
        return orderCode;
    }

    public void setOrderCode(String orderCode) {
        this.orderCode = orderCode;
    }

    public String getSapOrderNumber() {
        return sapOrderNumber;
    }

    public void setSapOrderNumber(String sapOrderNumber) {
        this.sapOrderNumber = sapOrderNumber;
    }

    public double getListPrice() {
        return listPrice;
    }

    public void setListPrice(double listPrice) {
        this.listPrice = listPrice;
    }

    public String getListPriceDisplay() {
        return listPriceDisplay;
    }

    public void setListPriceDisplay(String listPriceDisplay) {
        this.listPriceDisplay = listPriceDisplay;
    }

    public double getSalesPrice() {
        return salesPrice;
    }

    public void setSalesPrice(double salesPrice) {
        this.salesPrice = salesPrice;
    }

    public String getSalesPriceDisplay() {
        return salesPriceDisplay;
    }

    public void setSalesPriceDisplay(String salesPriceDisplay) {
        this.salesPriceDisplay = salesPriceDisplay;
    }

    public Date getRegisteredDateTime() {
        return registeredDateTime;
    }

    public void setRegisteredDateTime(Date registeredDateTime) {
        this.registeredDateTime = registeredDateTime;
    }

    public String getSapOrderType() {
        return sapOrderType;
    }

    public void setSapOrderType(String sapOrderType) {
        this.sapOrderType = sapOrderType;
    }

    public String getSapOrderTypeDisplay() {
        return sapOrderTypeDisplay;
    }

    public void setSapOrderTypeDisplay(String sapOrderTypeDisplay) {
        this.sapOrderTypeDisplay = sapOrderTypeDisplay;
    }

    public Integer getSapOrderSort() {
        return sapOrderSort;
    }
    public Integer getHasChildNum() {
        return hasChildNum;
    }

    public void setHasChildNum(Integer hasChildNum) {
        this.hasChildNum = hasChildNum;
    }
    public double getSapOrderAndChildSalesPriceSum() {
        return sapOrderAndChildSalesPriceSum;
    }

    public void setSapOrderAndChildSalesPriceSum(double sapOrderAndChildSalesPriceSum) {
        this.sapOrderAndChildSalesPriceSum = sapOrderAndChildSalesPriceSum;
    }

    public String getSapOrderAndChildSalesPriceSumDisplay() {
        return sapOrderAndChildSalesPriceSumDisplay;
    }

    public void setSapOrderAndChildSalesPriceSumDisplay(String sapOrderAndChildSalesPriceSumDisplay) {
        this.sapOrderAndChildSalesPriceSumDisplay = sapOrderAndChildSalesPriceSumDisplay;
    }

    public void setSapOrderSort(Integer sapOrderSort) {
        this.sapOrderSort = sapOrderSort;
    }

    public String getReturnCode() {
        return returnCode;
    }

    public void setReturnCode(String returnCode) {
        this.returnCode = returnCode;
    }

    public String getReturnCodeDisplay() {
        return returnCodeDisplay;
    }

    public void setReturnCodeDisplay(String returnCodeDisplay) {
        this.returnCodeDisplay = returnCodeDisplay;
    }

    public List<SubTest> getSubTest() {
        return subTest;
    }

    public void setSubTest(List<SubTest> subTest) {
        this.subTest = subTest;
    }

    //お支払日（空値の場合上に表示）
    private Date paymentDate;
    private String getPaymentDateDisplay;
    private String paymentMethodClassificationCode;
    private String paymentMethodClassificationDisplay;
    // 納品先グループID
    private String deliveryMethodGroupId;
    // お得意様コード
    private String clientCode;
    private String clientDisplay;
    // 納品日
    private Date salesDate;
    private String salesDateDisplay;
    // 納品方法
    private String salesClassificationCode;
    private String salesClassificationDisplay;
    // 注文番号
    private String orderCode;
    //伝票番号
    private String sapOrderNumber;
    //定価代金
    private double listPrice;
    private String listPriceDisplay;
    //お支払代金
    private double salesPrice;
    private String salesPriceDisplay;
    //伝票作成日時の降順
    private Date registeredDateTime;
    //品目の昇順
    private String sapOrderType;
    private String sapOrderTypeDisplay;
    private Integer sapOrderSort;

    private Integer hasChildNum;
    private double sapOrderAndChildSalesPriceSum;
    private String sapOrderAndChildSalesPriceSumDisplay;

    private String returnCode;
    private String returnCodeDisplay;

    private List<SubTest> subTest = null;


    @Override
    public String toString() {
        return "Test{" +
                "paymentDate=" + paymentDate +
                ", getPaymentDateDisplay='" + getPaymentDateDisplay + '\'' +
                ", paymentMethodClassificationCode='" + paymentMethodClassificationCode + '\'' +
                ", paymentMethodClassificationDisplay='" + paymentMethodClassificationDisplay + '\'' +
                ", deliveryMethodGroupId='" + deliveryMethodGroupId + '\'' +
                ", clientCode='" + clientCode + '\'' +
                ", clientDisplay='" + clientDisplay + '\'' +
                ", salesDate=" + salesDate +
                ", salesDateDisplay='" + salesDateDisplay + '\'' +
                ", salesClassificationCode='" + salesClassificationCode + '\'' +
                ", salesClassificationDisplay='" + salesClassificationDisplay + '\'' +
                ", orderCode='" + orderCode + '\'' +
                ", sapOrderNumber='" + sapOrderNumber + '\'' +
                ", listPrice=" + listPrice +
                ", listPriceDisplay='" + listPriceDisplay + '\'' +
                ", salesPrice=" + salesPrice +
                ", salesPriceDisplay='" + salesPriceDisplay + '\'' +
                ", registeredDateTime=" + registeredDateTime +
                ", sapOrderType='" + sapOrderType + '\'' +
                ", sapOrderTypeDisplay='" + sapOrderTypeDisplay + '\'' +
                ", sapOrderSort=" + sapOrderSort +
                ", returnCode='" + returnCode + '\'' +
                ", returnCodeDisplay='" + returnCodeDisplay + '\'' +
                ", subTest=" + subTest +
                '}';
    }

    public static void main(String[] args) {
        final Test test1 = new Test(new Date(Long.MAX_VALUE), "",
                "CD10", "通常振込",
                "03",
                "1001", "1001:gaojian1",
                new Date(2023 - 1900, 9, 24), "2023/9/24",
                "CD08", "CAP直送",
                "10001", "Offline-10001-Jt",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "JT", "JT", 1,
                "noLogin", "登録");
        final Test test2 = new Test(new Date(Long.MAX_VALUE), "",
                "CD10", "通常振込",
                "03",
                "1001", "1001:gaojian1",
                new Date(2023 - 1900, 9, 24), "2023/9/24",
                "CD08", "CAP直送",
                "10001", "Offline-10001-Tsn",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "TSN", "TSN", 2,
                "noLogin", "登録");
        test2.setHasChildNum(1);
        test2.setSapOrderAndChildSalesPriceSum(1500);
        test2.setSapOrderAndChildSalesPriceSumDisplay("\1500");
        final SubTest subtest1 = new SubTest(new Date(Long.MAX_VALUE), "",
                "CD10", "通常振込",
                "03",
                "1001", "1001:gaojian1",
                new Date(2023 - 1900, 9, 24), "2023/9/24",
                "CD08", "CAP直送",
                "10001", "Offline-10001-Tsn",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "ZC01", "CAP宅配料", 2,
                "noLogin", "-", new Date(2023 - 1900, 10, 20), "10001");
        final List<SubTest> subTestList = new ArrayList<>();
        subTestList.add(subtest1);
        test2.setSubTest(subTestList);

        final Test test3 = new Test(new Date(2023 - 1900, 9, 30), "2023/9/30",
                "CD70", "月次振替",
                "03",
                "1001", "1001:gaojian1",
                new Date(2023 - 1900, 9, 27), "2023/9/27",
                "CD03", "定期配達",
                "10001", "Offline-10001-CD2",
                0, "",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "CD2", "デバイス/アクセサリ", 3,
                "noLogin", "登録");
        final Test test4 = new Test(new Date(2023 - 1900, 9, 30), "2023/9/30",
                "CD70", "月次振替",
                "03",
                "1001", "1001:gaojian1",
                new Date(2023 - 1900, 9, 27), "2023/9/27",
                "CD03", "定期配達",
                "10001", "Offline-10001-CD3",
                0, "",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "CD3", "喫煙具", 4,
                "noLogin", "登録");


        final Test test5 = new Test(new Date(Long.MAX_VALUE), "",
                "CD10", "通常振込",
                "03",
                "1002", "1002:gaojian2",
                new Date(2023 - 1900, 9, 24), "2023/9/24",
                "CD08", "CAP直送",
                "10002", "Offline-10002-Jt",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "JT", "JT", 1,
                "noLogin", "登録");
        final Test test6 = new Test(new Date(Long.MAX_VALUE), "",
                "CD10", "通常振込",
                "03",
                "1002", "1002:gaojian2",
                new Date(2023 - 1900, 9, 24), "2023/9/24",
                "CD08", "CAP直送",
                "10002", "Offline-10002-Tsn",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "TSN", "TSN", 2,
                "noLogin", "登録");
        test6.setHasChildNum(1);
        test6.setSapOrderAndChildSalesPriceSum(1500);
        test6.setSapOrderAndChildSalesPriceSumDisplay("\1500");
        final SubTest subtest2 = new SubTest(new Date(Long.MAX_VALUE), "",
                "CD10", "通常振込",
                "03",
                "1002", "1002:gaojian2",
                new Date(2023 - 1900, 9, 24), "2023/9/24",
                "CD08", "CAP直送",
                "10002", "Offline-10002-Tsn",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "ZC01", "CAP宅配料", 2,
                "noLogin", "-", new Date(2023 - 1900, 10, 20), "10001");
        final List<SubTest> subTestList2 = new ArrayList<>();
        subTestList2.add(subtest2);
        test6.setSubTest(subTestList2);



        final Test test7 = new Test(new Date(2023 - 1900, 9, 9), "2023/9/9",
                "CD10", "通常振込",
                "02",
                "1001", "1001:gaojian1",
                new Date(2023 - 1900, 9, 25), "2023/9/25",
                "CD02", "引取",
                "10003", "Offline-10003-Tsn",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "TSN", "TSN", 2,
                "noLogin", "登録");
        final Test test8 = new Test(new Date(2023 - 1900, 9, 9), "2023/9/9",
                "CD10", "通常振込",
                "02",
                "1001", "1001:gaojian1",
                new Date(2023 - 1900, 9, 25), "2023/9/25",
                "CD02", "引取",
                "10004", "Offline-10004-JT",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "JT", "JT", 1,
                "noLogin", "登録");
        final Test test9 = new Test(new Date(2023 - 1900, 9, 9), "2023/9/9",
                "CD10", "通常振込",
                "02",
                "1001", "1001:gaojian1",
                new Date(2023 - 1900, 9, 25), "2023/9/25",
                "CD02", "引取",
                "10004", "Offline-10004-Tsn",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "TSN", "TSN", 2,
                "noLogin", "登録");
        final Test test10 = new Test(new Date(2023 - 1900, 9, 9), "2023/9/9",
                "CD10", "通常振込",
                "02",
                "1002", "1002:gaojian2",
                new Date(2023 - 1900, 9, 25), "2023/9/25",
                "CD02", "引取",
                "10005", "Offline-10005-JT",
                1100, "\1100",
                1000, "\1000",
                new Date(2023 - 1900, 10, 20),
                "JT", "JT", 1,
                "noLogin", "登録");

        final List<Test> testList = new ArrayList<>();
        testList.add(test2);
        testList.add(test3);
        testList.add(test1);
        testList.add(test4);
        testList.add(test5);
        testList.add(test6);
        testList.add(test7);
        testList.add(test8);
        testList.add(test9);
        testList.add(test10);

        // 按照指定属性进行分组
        Map<Date, Map<String, Map<String, List<Test>>>> groupedData = testList.stream()
                .collect(Collectors.groupingBy(
                        Test::getPaymentDate,
                        Collectors.groupingBy(
                                Test::getPaymentMethodClassificationCode,
                                Collectors.groupingBy(Test::getDeliveryMethodGroupId)
                        )
                ));
        // 将分组后的Map放入一个有序的List中
        List<Map<Date, Map<String, Map<String, List<Test>>>>> sortedList = new ArrayList<>();

        groupedData.entrySet().stream()
                .sorted(Map.Entry.<Date, Map<String, Map<String, List<Test>>>>comparingByKey(Comparator.reverseOrder()))
                .forEach(entry -> {
                    Map<String, Map<String, List<Test>>> sortedSecondMap = entry.getValue().entrySet().stream()
                            .sorted(Map.Entry.<String, Map<String, List<Test>>>comparingByKey())
                            .collect(Collectors.toMap(
                                    Map.Entry::getKey,
                                    Map.Entry::getValue,
                                    (oldValue, newValue) -> oldValue, LinkedHashMap::new
                            ));

                    Map<Date, Map<String, Map<String, List<Test>>>> result = new LinkedHashMap<>();
                    result.put(entry.getKey(), sortedSecondMap);
                    sortedList.add(result);
                });
        List<CustomBean> customBeans = new ArrayList<>();
        sortedList.forEach(entry -> {
            Date paymentDate = entry.keySet().iterator().next();
            Map<String, Map<String, List<Test>>> secondMap = entry.get(paymentDate);
            secondMap.forEach((paymentMethod, deliveryMethodMap) -> {
                deliveryMethodMap.forEach((deliveryMethod, tests) -> {
                    double listPriceSum = tests.stream().mapToDouble(Test::getSalesPrice).sum();
                    CustomBean bean = new CustomBean(
                            paymentDate,
                            tests.get(0).getGetPaymentDateDisplay(),
                            paymentMethod,
                            tests.get(0).getPaymentMethodClassificationDisplay(),
                            deliveryMethod,
                            listPriceSum
                    );

                    Map<String, Map<Date, Map<String, Map<String, List<Test>>>>> second2Map = tests.stream()
                            .collect(Collectors.groupingBy(
                                    Test::getClientCode,
                                    Collectors.groupingBy(
                                            Test::getSalesDate,
                                            Collectors.groupingBy(
                                                    Test::getSalesClassificationCode,
                                                    Collectors.groupingBy(
                                                            Test::getOrderCode
                                                    )
                                            )
                                    )
                            ));

                    List<CustomBean2> customBeans2 = new ArrayList<>();
                    second2Map.forEach((clientCode, clientMap) -> {
                        clientMap.forEach((salesDate, salesMap) -> {
                            salesMap.forEach((salesClassificationCode, orderMap) -> {
                                orderMap.forEach((orderCode, test2s) -> {
                                    double listPriceClientSum = test2s.stream().mapToDouble(Test::getSalesPrice).sum();
                                    CustomBean2 bean2 = new CustomBean2(
                                            clientCode,
                                            test2s.get(0).getClientDisplay(), // Assuming you have a method to fetch display
                                            salesDate,
                                            test2s.get(0).getSalesDateDisplay(), // Assuming you have a method to fetch display
                                            salesClassificationCode,
                                            test2s.get(0).getSalesClassificationDisplay(), // Assuming you have a method to fetch display
                                            orderCode,
                                            listPriceClientSum
                                    );
                                    bean2.setListTest(test2s);
                                    customBeans2.add(bean2);
                                });
                            });
                        });
                    });
                    customBeans2.sort(Comparator
                            .comparing(CustomBean2::getClientCode) // 按 clientCode 升序
                            .thenComparing(CustomBean2::getSalesDate, Comparator.reverseOrder()) // 按 salesDate 降序
                            .thenComparing(CustomBean2::getSalesClassificationCode, Comparator.reverseOrder()) // 按 salesClassificationCode 降序
                            .thenComparing(CustomBean2::getOrderCode, Comparator.reverseOrder()) // 按 orderCode 降序
                    );
                    List<CustomBean2> CustomBean2new=new ArrayList<>();
                    for(CustomBean2 customBean2:customBeans2){
                        List<Test> testListOrginal=customBean2.getListTest();
                        testListOrginal.sort(Comparator.comparing(Test::getSapOrderSort));
                        List<Test> testListNew=new ArrayList<>();
                        for(Test testold:testListOrginal){
                            testListNew.add(testold);
                            if(testold.getSubTest()!=null&&testold.getSubTest().size()>0){
                                List<SubTest> subTestsold=testold.getSubTest();
                                subTestsold.sort(Comparator.comparing(SubTest::getSubSalesDate,Comparator.reverseOrder()).thenComparing(SubTest::getSubSapOrderId));
                                for(SubTest subTestnew:subTestsold){
                                    Test testfist=new Test();
                                    testfist.setSapOrderTypeDisplay(subTestnew.getSapOrderTypeDisplay());
                                    testfist.setListPriceDisplay(subTestnew.getListPriceDisplay());
                                    testfist.setSalesPriceDisplay(subTestnew.getSalesPriceDisplay());
                                    testListNew.add(testfist);
                                }
                                testold.setSubTest(subTestsold);
                            }
                        }
                        customBean2.setListTest(testListNew);
                        CustomBean2new.add(customBean2);
                    }
//                    bean.setTestList(tests);
                    bean.setCustomBean2List(CustomBean2new);
                    for(CustomBean2 customBean2:customBeans2){
                        System.out.println("-----------"+customBean2.toString());
                    }
                    customBeans.add(bean);
                });
            });
        });
        for(CustomBean customBean:customBeans){
            System.out.println(customBean.toString());
        }
    }


}
