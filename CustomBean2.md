package com.tuling.designpattern.singleton;

import java.util.Date;
import java.util.List;

public class CustomBean2 {
    private String clientCode;
    private String clientDisplay;
    private Date salesDate;
    private String salesDateDisplay;
    private String salesClassificationCode;
    private String salesClassificationDisplay;
    private String orderCode;
    private double listPriceClientSum;
    private List<Test> listTest;

    public CustomBean2(String clientCode, String clientDisplay, Date salesDate, String salesDateDisplay,
                       String salesClassificationCode, String salesClassificationDisplay, String orderCode,
                       double listPriceClientSum) {
        this.clientCode = clientCode;
        this.clientDisplay = clientDisplay;
        this.salesDate = salesDate;
        this.salesDateDisplay = salesDateDisplay;
        this.salesClassificationCode = salesClassificationCode;
        this.salesClassificationDisplay = salesClassificationDisplay;
        this.orderCode = orderCode;
        this.listPriceClientSum = listPriceClientSum;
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

    public double getListPriceClientSum() {
        return listPriceClientSum;
    }

    public void setListPriceClientSum(double listPriceClientSum) {
        this.listPriceClientSum = listPriceClientSum;
    }

    public List<Test> getListTest() {
        return listTest;
    }

    public void setListTest(List<Test> listTest) {
        this.listTest = listTest;
    }

    @Override
    public String toString() {
        return "CustomBean2{" +
                "clientCode='" + clientCode + '\'' +
                ", clientDisplay='" + clientDisplay + '\'' +
                ", salesDate='" + salesDate + '\'' +
                ", salesDateDisplay='" + salesDateDisplay + '\'' +
                ", salesClassificationCode='" + salesClassificationCode + '\'' +
                ", salesClassificationDisplay='" + salesClassificationDisplay + '\'' +
                ", orderCode='" + orderCode + '\'' +
                ", listPriceClientSum=" + listPriceClientSum +
                ", listTest=" + listTest +
                '}';
    }
}

