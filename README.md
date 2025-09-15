package code1;
import java.util.Date;
import java.util.Scanner;
public class Sinhvien extends nguoi {
    private String StudentID;
    private String Train;
    
    public Sinhvien() {}
    public Sinhvien(String name, Date birthday, String sex, int Identitycard, String StudentID, String Train) {
        super(name, birthday, sex, Identitycard);
        this.StudentID = StudentID;
        this.Train = Train;
    }
    public String getStudentID() {return StudentID; }
    public void setStudentID(String StudentID) {this.StudentID = StudentID; }
    
    public String getTrain() {return Train; }
    public void setTrain(String Train) {this.Train = Train; }
    
    public void ConductEvaluation(){
        System.out.println
    }
} 

