package Test1;


import javax.smartcardio.CardException;
import java.io.BufferedReader;
import java.io.File;
import java.io.FileReader;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.*;

/**
 * Created by tripatt1 on 27/10/2017.
 */
public class CardDetail {

    public static void main(String[] args) throws CreditCardException, CardException {
        CardDetail cardDetail = new CardDetail();
        Map<Integer, Map<String, CreditCardVO>> map = cardDetail.calculateCardFineDetails("C:\\keerthi\\repository\\Practice\\src\\Test\\input");
        SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy");

        for (Map.Entry<Integer, Map<String, CreditCardVO>> m1 : map.entrySet()) {
            Map<String, CreditCardVO> m2 = m1.getValue();
            for (Map.Entry<String, CreditCardVO> m3 : m2.entrySet()) {
                CreditCardVO cr = m3.getValue();
                System.out.println(cr.getCreditCardNumber() + "|" + cr.getCustomerName() + "|" + cr.getBillAmount() + "|" + sdf.format(cr.getDueDate()) + "|" + sdf.format(cr.getPaymentDate()) + "|" + cr.getFine() + "|" + cr.getGrade());
            }
        }
    }

    private Map<Integer, Map<String, CreditCardVO>> calculateCardFineDetails(String filePath) throws CreditCardException, CardException {

        Map<Integer, Map<String, CreditCardVO>> map = new HashMap<>();
        File file = new File(filePath);
        if (!file.exists()) {
            throw new CreditCardException("Invalid file path");
        } else {
            try {
                BufferedReader br = new BufferedReader(new FileReader(file));
                Map<String, CreditCardVO> visaMap = new LinkedHashMap();
                Map<String, CreditCardVO> amexMap = new LinkedHashMap();
                List<CreditCardVO> visaList = new ArrayList();
                List<CreditCardVO> amexList = new ArrayList();
                String line = null;

                while ((line = br.readLine()) != null) {
                    CreditCardVO creditCardVO = new CreditCardVO();
                    String[] strArr = line.split("\\|");

                    // customer name and bill amount
                    creditCardVO.setCustomerName(strArr[1]);
                    creditCardVO.setBillAmount(Integer.valueOf(strArr[2]));

                    // credit card number
                    String cardNumber = strArr[0];
                    if (cardNumber.matches("[4]{1}[0-9]{15}")) {
                        creditCardVO.setCreditCardNumber(cardNumber);
                        visaList.add(creditCardVO);
                    } else if (cardNumber.matches("(34|37){1}[0-9]{13}")) {
                        creditCardVO.setCreditCardNumber(cardNumber);
                        amexList.add(creditCardVO);
                    } else {
                        throw new CardException("Invalid credit card numeber");
                    }

                    // date
                    try {
                        SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy");
                        Date dueDate = sdf.parse(strArr[3]);
                        creditCardVO.setDueDate(dueDate);
                        Date paymentDate = sdf.parse(strArr[4]);
                        creditCardVO.setPaymentDate(paymentDate);
                    } catch (ParseException var16) {
                        throw new CreditCardException("invalid date format");
                    }
                }

                // for visaList and amex list
                    for (CreditCardVO cardVO : visaList) {
                        if (cardVO.getPaymentDate().getTime() < cardVO.getDueDate().getTime()) {
                            cardVO.setGrade("A");
                        } else {
                            cardVO.setGrade("B");
                            long diff = cardVO.getPaymentDate().getTime() - cardVO.getDueDate().getTime();
                            int days = (int) (diff / 86400000L);
                            if (days <= 5) {
                                cardVO.setFine((double) cardVO.getBillAmount() * 0.1D);
                            } else {
                                cardVO.setFine((double) cardVO.getBillAmount() * 0.2D);
                            }
                        }
                        removeDuplicates(visaMap,cardVO);
                    }

                    for (CreditCardVO cardVO : amexList) {
                        if (cardVO.getPaymentDate().getTime() < cardVO.getDueDate().getTime()) {
                            cardVO.setGrade("A");
                        } else {
                            cardVO.setGrade("B");
                            long diff = cardVO.getPaymentDate().getTime() - cardVO.getDueDate().getTime();
                            int days = (int) (diff / 86400000L);
                            if (days <= 5) {
                                cardVO.setFine((double) cardVO.getBillAmount() * 0.1D);
                            } else if (cardVO.getBillAmount() < 15000) {
                                cardVO.setFine((double) cardVO.getBillAmount() * 0.2D);
                            } else {
                                cardVO.setFine((double) cardVO.getBillAmount() * 0.3D);
                            }
                        }
                        removeDuplicates(amexMap,cardVO);
                    }
                    map.put(1, visaMap);
                    map.put(2, amexMap);



            } catch (Exception ex) {
                throw new CardException(ex.getMessage());
            }
        }

        return map;
    }

    private void removeDuplicates(Map<String, CreditCardVO> map, CreditCardVO cardVO) {
        if(map.containsKey(cardVO.getCreditCardNumber())) {
            if(((CreditCardVO)map.get(cardVO.getCreditCardNumber())).getPaymentDate().getTime() < cardVO.getPaymentDate().getTime()) {
                map.put(cardVO.getCreditCardNumber(), cardVO);
            }
        } else {
            map.put(cardVO.getCreditCardNumber(), cardVO);
        }

    }
}

class CreditCardVO {
    private String creditCardNumber;
    private String customerName;
    private int billAmount;
    private Date dueDate;
    private Date paymentDate;
    private double fine;
    private String grade;

    CreditCardVO() {
    }

    public String getCreditCardNumber() {
        return this.creditCardNumber;
    }

    public void setCreditCardNumber(String creditCardNumber) {
        this.creditCardNumber = creditCardNumber;
    }

    public String getCustomerName() {
        return this.customerName;
    }

    public void setCustomerName(String customerName) {
        this.customerName = customerName;
    }

    public int getBillAmount() {
        return this.billAmount;
    }

    public void setBillAmount(int billAmount) {
        this.billAmount = billAmount;
    }

    public Date getDueDate() {
        return this.dueDate;
    }

    public void setDueDate(Date dueDate) {
        this.dueDate = dueDate;
    }

    public Date getPaymentDate() {
        return this.paymentDate;
    }

    public void setPaymentDate(Date paymentDate) {
        this.paymentDate = paymentDate;
    }

    public double getFine() {
        return this.fine;
    }

    public void setFine(double fine) {
        this.fine = fine;
    }

    public String getGrade() {
        return this.grade;
    }

    public void setGrade(String grade) {
        this.grade = grade;
    }

    public String toString() {
        return "CreditCardVO{creditCardNumber='" + this.creditCardNumber + '\'' + ", customerName='" + this.customerName + '\'' + ", billAmount=" + this.billAmount + ", dueDate=" + this.dueDate + ", paymentDate=" + this.paymentDate + ", fine=" + this.fine + ", grade='" + this.grade + '\'' + '}';
    }
}

