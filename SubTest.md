package com.tuling.designpattern.singleton;

import java.util.Date;

public class SubTest extends Test{
    public Date getSubSalesDate() {
        return subSalesDate;
    }

    public void setSubSalesDate(Date subSalesDate) {
        this.subSalesDate = subSalesDate;
    }

    public String getSubSapOrderId() {
        return subSapOrderId;
    }

    public void setSubSapOrderId(String subSapOrderId) {
        this.subSapOrderId = subSapOrderId;
    }

    private Date subSalesDate;
    private String subSapOrderId;
    public SubTest(){};
    public SubTest(Date paymentDate, String getPaymentDateDisplay, String paymentMethodClassificationCode, String paymentMethodClassificationDisplay, String deliveryMethodGroupId, String clientCode, String clientDisplay, Date salesDate, String salesDateDisplay, String salesClassificationCode, String salesClassificationDisplay, String orderCode, String sapOrderNumber, double listPrice, String listPriceDisplay, double salesPrice, String salesPriceDisplay, Date registeredDateTime, String sapOrderType, String sapOrderTypeDisplay, Integer sapOrderSort, String returnCode, String returnCodeDisplay,Date subSalesDate,String subSapOrderId) {
        super(paymentDate, getPaymentDateDisplay, paymentMethodClassificationCode, paymentMethodClassificationDisplay, deliveryMethodGroupId, clientCode, clientDisplay, salesDate, salesDateDisplay, salesClassificationCode, salesClassificationDisplay, orderCode, sapOrderNumber, listPrice, listPriceDisplay, salesPrice, salesPriceDisplay, registeredDateTime, sapOrderType, sapOrderTypeDisplay, sapOrderSort, returnCode, returnCodeDisplay);
        this.subSalesDate=subSalesDate;
        this.subSapOrderId=subSapOrderId;
    }

}
