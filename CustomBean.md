package com.tuling.designpattern.singleton;
import java.util.Date;
import java.util.List;

public class CustomBean {
    private Date paymentDate;
    private String getPaymentDateDisplay;
    private String paymentMethodClassificationCode;
    private String paymentMethodClassificationDisplay;
    private String deliveryMethodGroupId;
    private double listPriceTotalSum;
    private List<Test> testList;

    public List<CustomBean2> getCustomBean2List() {
        return customBean2List;
    }

    public void setCustomBean2List(List<CustomBean2> customBean2List) {
        this.customBean2List = customBean2List;
    }

    private List<CustomBean2> customBean2List;
    public List<Test> getTestList() {
        return testList;
    }

    public void setTestList(List<Test> testList) {
        this.testList = testList;
    }
    public CustomBean(Date paymentDate, String getPaymentDateDisplay,
                      String paymentMethodClassificationCode, String paymentMethodClassificationDisplay,
                      String deliveryMethodGroupId, double listPriceTotalSum) {
        this.paymentDate = paymentDate;
        this.getPaymentDateDisplay = getPaymentDateDisplay;
        this.paymentMethodClassificationCode = paymentMethodClassificationCode;
        this.paymentMethodClassificationDisplay = paymentMethodClassificationDisplay;
        this.deliveryMethodGroupId = deliveryMethodGroupId;
        this.listPriceTotalSum = listPriceTotalSum;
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

    public double getListPriceTotalSum() {
        return listPriceTotalSum;
    }

    public void setListPriceTotalSum(double listPriceTotalSum) {
        this.listPriceTotalSum = listPriceTotalSum;
    }

    @Override
    public String toString() {
        return "CustomBean{" +
                "paymentDate=" + paymentDate +
                ", getPaymentDateDisplay='" + getPaymentDateDisplay + '\'' +
                ", paymentMethodClassificationCode='" + paymentMethodClassificationCode + '\'' +
                ", paymentMethodClassificationDisplay='" + paymentMethodClassificationDisplay + '\'' +
                ", deliveryMethodGroupId='" + deliveryMethodGroupId + '\'' +
                ", listPriceTotalSum=" + listPriceTotalSum +'\'' + ", listPriceTotalSum={" +testList.size()+
                '}';
    }
}
