Appendix A - Source Code Listing
The complete source code of the application follows, grouped by package. Each file begins with a short explanation of its role. All files are in src/main/java/lhm/... unless stated otherwise.
Build file
pom.xml
Explanation: Maven build file: Java 17, UTF-8, JUnit 5 (test scope), surefire plugin, main class lhm.app.Main.
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>lhm</groupId>
    <artifactId>lhm-system</artifactId>
    <version>1.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <exec.mainClass>lhm.app.Main</exec.mainClass>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>
        </plugins>
    </build>
</project>

Package lhm.ocl
lhm/ocl/ConstraintViolationException.java
Explanation: Run-time exception that represents a violated OCL constraint. It stores the kind (invariant / pre / post), the constraint id and the OCL text so every failure is traceable to section 2.
package lhm.ocl;

/**
 * Thrown when an OCL constraint (invariant, pre-condition or post-condition)
 * is violated at run time. Carries the constraint id and its OCL text so that
 * the failure is traceable back to the OCL table in the report.
 */
public class ConstraintViolationException extends RuntimeException {

    /** The three OCL constraint stereotypes. */
    public enum Kind { INVARIANT, PRECONDITION, POSTCONDITION }

    private final Kind kind;
    private final String constraintName;
    private final String ocl;

    public ConstraintViolationException(Kind kind, String constraintName, String ocl) {
        super(kind + " " + constraintName + " violated  [OCL: " + ocl + "]");
        this.kind = kind;
        this.constraintName = constraintName;
        this.ocl = ocl;
    }

    public Kind getKind() { return kind; }
    public String getConstraintName() { return constraintName; }
    public String getOcl() { return ocl; }
}

lhm/ocl/Ocl.java
Explanation: The design-by-contract engine. Ocl.inv / pre / post take a boolean Java translation of an OCL expression, its id and its OCL text and throw ConstraintViolationException if the expression is false.
package lhm.ocl;

import lhm.ocl.ConstraintViolationException.Kind;

/**
 * Tiny design-by-contract helper that executes OCL constraints.
 * Each OCL statement from the report is translated into one boolean Java
 * expression and checked with inv(), pre() or post().
 */
public final class Ocl {

    private Ocl() { }

    /** context C inv name: condition */
    public static void inv(boolean condition, String name, String ocl) {
        if (!condition) {
            throw new ConstraintViolationException(Kind.INVARIANT, name, ocl);
        }
    }

    /** context C::op() pre name: condition */
    public static void pre(boolean condition, String name, String ocl) {
        if (!condition) {
            throw new ConstraintViolationException(Kind.PRECONDITION, name, ocl);
        }
    }

    /** context C::op() post name: condition */
    public static void post(boolean condition, String name, String ocl) {
        if (!condition) {
            throw new ConstraintViolationException(Kind.POSTCONDITION, name, ocl);
        }
    }
}

Package lhm.model
lhm/model/Money.java
Explanation: Immutable value object (BigDecimal, 2 dp, HALF_UP). Encapsulation + avoids floating-point money errors. Used by every cost calculation.
package lhm.model;

import java.math.BigDecimal;
import java.math.RoundingMode;

/** Immutable monetary value (GBP) - avoids floating point rounding errors. */
public final class Money implements Comparable<Money> {

    public static final Money ZERO = new Money(BigDecimal.ZERO);

    private final BigDecimal amount;

    private Money(BigDecimal amount) {
        this.amount = amount.setScale(2, RoundingMode.HALF_UP);
    }

    public static Money of(double value) { return new Money(BigDecimal.valueOf(value)); }
    public static Money of(String value) { return new Money(new BigDecimal(value)); }

    public Money plus(Money other)  { return new Money(amount.add(other.amount)); }
    public Money minus(Money other) { return new Money(amount.subtract(other.amount)); }
    public Money times(double factor) { return new Money(amount.multiply(BigDecimal.valueOf(factor))); }
    public Money min(Money other)   { return compareTo(other) <= 0 ? this : other; }
    public boolean isNegative()     { return amount.signum() < 0; }
    public BigDecimal getAmount()   { return amount; }

    @Override public int compareTo(Money o) { return amount.compareTo(o.amount); }
    @Override public boolean equals(Object o) { return o instanceof Money m && amount.equals(m.amount); }
    @Override public int hashCode() { return amount.hashCode(); }
    @Override public String toString() { return "GBP " + amount.toPlainString(); }
}

lhm/model/ItemType.java
Explanation: Enum of the five treatment item categories; also the category used to group the printed patient history.
package lhm.model;
/** Categories of treatment item (also used to group the patient history). */
public enum ItemType { OPERATION, VACCINATION, CONSULTATION, CHECKUP, MEDICINE }

lhm/model/CourseStatus.java
Explanation: Life-cycle states of a TreatmentCourse: PROPOSED -> ACTIVE -> COMPLETED, or CANCELLED (and back to ACTIVE by restart).
package lhm.model;
/** Life-cycle of a TreatmentCourse. */
public enum CourseStatus { PROPOSED, ACTIVE, COMPLETED, CANCELLED }

lhm/model/AppointmentStatus.java
Explanation: Enum for appointment state.
package lhm.model;
public enum AppointmentStatus { BOOKED, CONFIRMED, CANCELLED }

lhm/model/PrescriptionStatus.java
Explanation: Enum for prescription state (suspend / cancel at any time).
package lhm.model;
public enum PrescriptionStatus { ACTIVE, SUSPENDED, CANCELLED }

lhm/model/PayerType.java
Explanation: Enum: who pays an invoice (client or insurer).
package lhm.model;
public enum PayerType { CLIENT, INSURER }

lhm/model/Channel.java
Explanation: Enum of notification channels a patient can prefer.
package lhm.model;
/** Notification channels a patient can prefer. New channel = new constant + new sender class. */
public enum Channel { EMAIL, SMS }

lhm/model/HistoryEntry.java
Explanation: Java record - immutable line of the patient history (category, date, description).
package lhm.model;

import java.time.LocalDate;

/** One line of a patient's treatment history. */
public record HistoryEntry(ItemType category, LocalDate date, String description) { }

lhm/model/AllergyConflictException.java
Explanation: Specialised constraint violation used for alternative flow A2 (allergy alert). Inheritance.
package lhm.model;

import lhm.ocl.ConstraintViolationException;

/** Raised when a treatment item contains a substance the patient is allergic to (alternative flow A2). */
public class AllergyConflictException extends ConstraintViolationException {
    private final String substance;

    public AllergyConflictException(String substance, String ocl) {
        super(Kind.PRECONDITION, "OP-03a", ocl);
        this.substance = substance;
    }

    public String getSubstance() { return substance; }
}

lhm/model/Person.java
Explanation: Abstract superclass with identity and contact data; pre-condition rejects blank names. Inheritance + abstraction.
package lhm.model;

import lhm.ocl.Ocl;

/** Abstract base class: common identity and contact data (Abstraction + Inheritance). */
public abstract class Person {
    private final String name;
    private String contactNumber;
    private String email;
    private String address;

    protected Person(String name, String contactNumber, String email, String address) {
        Ocl.pre(name != null && !name.isBlank(), "OP-01a",
                "context Person::Person(name) pre: name->notEmpty() and name.size() > 0");
        this.name = name;
        this.contactNumber = contactNumber;
        this.email = email;
        this.address = address;
    }

    public String getName() { return name; }
    public String getContactNumber() { return contactNumber; }
    public String getEmail() { return email; }
    public String getAddress() { return address; }

    public void updateContact(String contactNumber, String email, String address) {
        this.contactNumber = contactNumber;
        this.email = email;
        this.address = address;
    }

    public String getContactDetails() {
        return name + " | " + contactNumber + " | " + email + " | " + address;
    }
}

lhm/model/ClinicalReport.java
Explanation: Report with attached documents; part of the MedicalRecord (composition 1 to 0..*).
package lhm.model;

import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/** A clinical report with attached documents (part of a MedicalRecord). */
public class ClinicalReport {
    private final String reportId;
    private final String content;
    private final LocalDate date;
    private final List<String> attachments = new ArrayList<>();

    public ClinicalReport(String reportId, String content, LocalDate date) {
        this.reportId = reportId;
        this.content = content;
        this.date = date;
    }

    public void attachDocument(String documentName) { attachments.add(documentName); }

    public String getReportId() { return reportId; }
    public String getContent() { return content; }
    public LocalDate getDate() { return date; }
    public List<String> getAttachments() { return Collections.unmodifiableList(attachments); }
}

lhm/model/MedicalRecord.java
Explanation: Allergies (invariant INV-02: unique), history, reports. getTreatments(category, from, to) filters by category and period; printHistory() groups by category then year (UC-01 step 4).
package lhm.model;

import lhm.ocl.Ocl;

import java.time.LocalDate;
import java.util.*;

/** Lifetime record of a patient: allergies, treatment history and clinical reports. */
public class MedicalRecord {
    private final String recordId;
    private final List<String> allergies = new ArrayList<>();
    private final List<ClinicalReport> reports = new ArrayList<>();
    private final List<HistoryEntry> history = new ArrayList<>();

    public MedicalRecord(String recordId) { this.recordId = recordId; }

    public String getRecordId() { return recordId; }

    /** Adds an allergy; duplicates (case-insensitive) are ignored so INV-02 always holds. */
    public void addAllergy(String substance) {
        Ocl.pre(substance != null && !substance.isBlank(), "OP-16a",
                "context MedicalRecord::addAllergy(s) pre: s->notEmpty() and s.size() > 0");
        if (!hasAllergy(substance)) {
            allergies.add(substance.trim());
        }
        Ocl.inv(allergiesAreUnique(), "INV-02",
                "context MedicalRecord inv: self.allergies->isUnique(a | a.toLower())");
    }

    private boolean allergiesAreUnique() {
        Set<String> seen = new HashSet<>();
        for (String a : allergies) {
            if (!seen.add(a.toLowerCase())) return false;
        }
        return true;
    }

    public boolean hasAllergy(String substance) {
        for (String a : allergies) {
            if (a.equalsIgnoreCase(substance.trim())) return true;
        }
        return false;
    }

    public List<String> getAllergies() { return Collections.unmodifiableList(allergies); }

    public void addReport(ClinicalReport r) { reports.add(r); }
    public List<ClinicalReport> getReports() { return Collections.unmodifiableList(reports); }

    public void recordTreatment(ItemType category, LocalDate date, String description) {
        history.add(new HistoryEntry(category, date, description));
    }

    /** All history entries of one category between two dates (inclusive). */
    public List<HistoryEntry> getTreatments(ItemType category, LocalDate from, LocalDate to) {
        Ocl.pre(!from.isAfter(to), "OP-15a",
                "context MedicalRecord::getTreatments(c, from, to) pre: from <= to");
        List<HistoryEntry> result = new ArrayList<>();
        for (HistoryEntry e : history) {
            if (e.category() == category && !e.date().isBefore(from) && !e.date().isAfter(to)) {
                result.add(e);
            }
        }
        Ocl.post(result.stream().allMatch(e -> e.category() == category
                        && !e.date().isBefore(from) && !e.date().isAfter(to)), "OP-15b",
                "post: result->forAll(e | e.category = c and e.date >= from and e.date <= to)");
        return result;
    }

    /** Printable history grouped by treatment category and then by year (time interval). */
    public String printHistory() {
        if (history.isEmpty()) return "(no previous treatments)";
        StringBuilder sb = new StringBuilder();
        for (ItemType cat : ItemType.values()) {
            TreeMap<Integer, List<HistoryEntry>> byYear = new TreeMap<>();
            for (HistoryEntry e : history) {
                if (e.category() == cat) {
                    byYear.computeIfAbsent(e.date().getYear(), y -> new ArrayList<>()).add(e);
                }
            }
            if (byYear.isEmpty()) continue;
            sb.append(cat).append('\n');
            for (Map.Entry<Integer, List<HistoryEntry>> year : byYear.entrySet()) {
                sb.append("  ").append(year.getKey()).append('\n');
                for (HistoryEntry e : year.getValue()) {
                    sb.append("    ").append(e.date()).append(" - ").append(e.description()).append('\n');
                }
            }
        }
        return sb.toString();
    }
}

lhm/model/Patient.java
Explanation: The client. Creates its own MedicalRecord (composition, INV-01); insured is a derived property; getValidPolicy() implements A4 (invalid policy => self-paying).
package lhm.model;

import lhm.ocl.Ocl;

import java.time.LocalDate;
import java.util.*;

/** The client of the hospital. Owns exactly one MedicalRecord (composition, multiplicity 1). */
public class Patient extends Person {
    private final String patientId;
    private final LocalDate dateOfBirth;
    private final MedicalRecord medicalRecord;
    private final List<InsurancePolicy> policies = new ArrayList<>();
    private final List<Appointment> appointments = new ArrayList<>();
    private final List<TreatmentCourse> courses = new ArrayList<>();
    private Channel preferredChannel = Channel.EMAIL;

    public Patient(String patientId, String name, String contactNumber, String email,
                   String address, LocalDate dateOfBirth) {
        super(name, contactNumber, email, address);
        Ocl.pre(patientId != null && !patientId.isBlank(), "OP-01b",
                "context Patient::Patient(id) pre: id->notEmpty()");
        Ocl.pre(dateOfBirth != null && dateOfBirth.isBefore(LocalDate.now().plusDays(1)), "OP-01c",
                "context Patient::Patient(dob) pre: dob <= Date::today()");
        this.patientId = patientId;
        this.dateOfBirth = dateOfBirth;
        this.medicalRecord = new MedicalRecord("MR-" + patientId);
        Ocl.inv(medicalRecord != null, "INV-01",
                "context Patient inv: not self.medicalRecord.oclIsUndefined()");
    }

    public String getPatientId() { return patientId; }
    public LocalDate getDateOfBirth() { return dateOfBirth; }
    public MedicalRecord getMedicalRecord() { return medicalRecord; }
    public MedicalRecord getFullHistory() { return medicalRecord; }
    public Channel getPreferredChannel() { return preferredChannel; }
    public void setPreferredChannel(Channel c) { this.preferredChannel = c; }

    /** derive: insured = self.policies->notEmpty() */
    public boolean isInsured() { return !policies.isEmpty(); }

    public void addPolicy(InsurancePolicy p) { policies.add(p); }
    public List<InsurancePolicy> getPolicies() { return Collections.unmodifiableList(policies); }

    /** First policy that the insurer still confirms as valid (alternative flow A4). */
    public Optional<InsurancePolicy> getValidPolicy() {
        return policies.stream().filter(InsurancePolicy::isValid).findFirst();
    }

    void addAppointment(Appointment a) { appointments.add(a); }
    void addCourse(TreatmentCourse c) { courses.add(c); }
    public List<Appointment> getAppointments() { return Collections.unmodifiableList(appointments); }
    public List<TreatmentCourse> getCourses() { return Collections.unmodifiableList(courses); }
}

lhm/model/Practitioner.java
Explanation: Abstract medical staff with specialty and availability; abstract describeRole() is polymorphic.
package lhm.model;

/** Abstract medical staff member; concrete kinds are Surgeon and Consultant. */
public abstract class Practitioner extends Person {
    private final String staffId;
    private final String specialty;
    private boolean available = true;

    protected Practitioner(String staffId, String name, String contactNumber, String email,
                           String address, String specialty) {
        super(name, contactNumber, email, address);
        this.staffId = staffId;
        this.specialty = specialty;
    }

    public String getStaffId() { return staffId; }
    public String getSpecialty() { return specialty; }
    public boolean isAvailable() { return available; }
    public void setAvailable(boolean available) { this.available = available; }

    /** Polymorphic: each kind of practitioner describes its own role. */
    public abstract String describeRole();
}

lhm/model/Surgeon.java
Explanation: Practitioner subclass that performs operations.
package lhm.model;

public class Surgeon extends Practitioner {
    private final String theatreQualification;

    public Surgeon(String staffId, String name, String contactNumber, String email,
                   String address, String specialty, String theatreQualification) {
        super(staffId, name, contactNumber, email, address, specialty);
        this.theatreQualification = theatreQualification;
    }

    public String getTheatreQualification() { return theatreQualification; }

    public String performOperation(Operation op) {
        return getName() + " performs " + op.getDescription() + " in " + op.getTheatre();
    }

    @Override public String describeRole() { return "Surgeon (" + getSpecialty() + ")"; }
}

lhm/model/Consultant.java
Explanation: Practitioner subclass that conducts consultations.
package lhm.model;

public class Consultant extends Practitioner {
    private final String clinic;

    public Consultant(String staffId, String name, String contactNumber, String email,
                      String address, String specialty, String clinic) {
        super(staffId, name, contactNumber, email, address, specialty);
        this.clinic = clinic;
    }

    public String getClinic() { return clinic; }

    public String conduct(Consultation c) {
        return getName() + " conducts " + c.getDescription() + " at " + clinic;
    }

    @Override public String describeRole() { return "Consultant (" + getSpecialty() + ")"; }
}

lhm/model/Appointment.java
Explanation: Abstract appointment; confirm()/cancel() have OCL pre/post; linkCourse() enforces multiplicity 0..1.
package lhm.model;

import lhm.ocl.Ocl;

import java.time.LocalDateTime;

/** Abstract appointment; subclasses model the two entry channels (walk-in and on-line). */
public abstract class Appointment {
    private final String appointmentId;
    private final Patient patient;
    private final LocalDateTime dateTime;
    private AppointmentStatus status = AppointmentStatus.BOOKED;
    private TreatmentCourse course;          // multiplicity 0..1

    protected Appointment(String appointmentId, Patient patient, LocalDateTime dateTime) {
        Ocl.pre(patient != null && dateTime != null, "OP-13a",
                "context Appointment::Appointment(p, dt) pre: not p.oclIsUndefined() and not dt.oclIsUndefined()");
        this.appointmentId = appointmentId;
        this.patient = patient;
        this.dateTime = dateTime;
        patient.addAppointment(this);
    }

    public abstract String getChannelDescription();

    public void confirm() {
        Ocl.pre(status == AppointmentStatus.BOOKED, "OP-13b",
                "context Appointment::confirm() pre: self.status = AppointmentStatus::BOOKED");
        status = AppointmentStatus.CONFIRMED;
        Ocl.post(status == AppointmentStatus.CONFIRMED, "OP-13c",
                "context Appointment::confirm() post: self.status = AppointmentStatus::CONFIRMED");
    }

    public void cancel() {
        Ocl.pre(status != AppointmentStatus.CANCELLED, "OP-13d",
                "context Appointment::cancel() pre: self.status <> AppointmentStatus::CANCELLED");
        status = AppointmentStatus.CANCELLED;
    }

    void linkCourse(TreatmentCourse c) {
        Ocl.pre(course == null, "OP-13e",
                "context Appointment::linkCourse(c) pre: self.course->isEmpty()   -- multiplicity 0..1");
        this.course = c;
    }

    public String getAppointmentId() { return appointmentId; }
    public Patient getPatient() { return patient; }
    public LocalDateTime getDateTime() { return dateTime; }
    public AppointmentStatus getStatus() { return status; }
    public TreatmentCourse getCourse() { return course; }
}

lhm/model/WalkInAppointment.java
Explanation: Appointment subclass for reception walk-ins.
package lhm.model;

import java.time.LocalDateTime;

public class WalkInAppointment extends Appointment {
    private final String receptionDesk;

    public WalkInAppointment(String id, Patient patient, LocalDateTime dateTime, String receptionDesk) {
        super(id, patient, dateTime);
        this.receptionDesk = receptionDesk;
    }

    public String getReceptionDesk() { return receptionDesk; }

    @Override public String getChannelDescription() { return "Walk-in at " + receptionDesk; }
}

lhm/model/OnlineAppointment.java
Explanation: Appointment subclass for web bookings.
package lhm.model;

import java.time.LocalDateTime;

public class OnlineAppointment extends Appointment {
    private final String bookingRef;

    public OnlineAppointment(String id, Patient patient, LocalDateTime dateTime, String bookingRef) {
        super(id, patient, dateTime);
        this.bookingRef = bookingRef;
    }

    public String getBookingRef() { return bookingRef; }

    @Override public String getChannelDescription() { return "On-line booking " + bookingRef; }
}

lhm/model/TreatmentItem.java
Explanation: Abstract service item; abstract calculateCost() is the polymorphic hook; getSubstances() feeds the allergy check.
package lhm.model;

import lhm.ocl.Ocl;

import java.util.List;

/**
 * Abstract service that can form part of a TreatmentCourse.
 * Subclasses override calculateCost() - this is the polymorphic hook used by TreatmentCourse.
 */
public abstract class TreatmentItem {
    private final String itemId;
    private final String description;
    private final Money baseCost;

    protected TreatmentItem(String itemId, String description, Money baseCost) {
        Ocl.pre(baseCost != null && !baseCost.isNegative(), "INV-14",
                "context TreatmentItem inv: self.baseCost >= 0");
        this.itemId = itemId;
        this.description = description;
        this.baseCost = baseCost;
    }

    public abstract ItemType getType();
    public abstract Money calculateCost();

    /** Substances contained in the item (used for the allergy check). Default: none. */
    public List<String> getSubstances() { return List.of(); }

    public String getItemId() { return itemId; }
    public String getDescription() { return description; }
    protected Money getBaseCost() { return baseCost; }
}

lhm/model/Operation.java
Explanation: Cost = base + theatre fee.
package lhm.model;

public class Operation extends TreatmentItem {
    private final String theatre;
    private final Money theatreFee;

    public Operation(String itemId, String description, Money baseCost, String theatre, Money theatreFee) {
        super(itemId, description, baseCost);
        this.theatre = theatre;
        this.theatreFee = theatreFee;
    }

    public String getTheatre() { return theatre; }
    @Override public ItemType getType() { return ItemType.OPERATION; }
    @Override public Money calculateCost() { return getBaseCost().plus(theatreFee); }
}

lhm/model/Vaccination.java
Explanation: Cost = base; substance = vaccine type.
package lhm.model;

import java.util.List;

public class Vaccination extends TreatmentItem {
    private final String vaccineType;

    public Vaccination(String itemId, String description, Money baseCost, String vaccineType) {
        super(itemId, description, baseCost);
        this.vaccineType = vaccineType;
    }

    public String getVaccineType() { return vaccineType; }
    @Override public ItemType getType() { return ItemType.VACCINATION; }
    @Override public Money calculateCost() { return getBaseCost(); }
    @Override public List<String> getSubstances() { return List.of(vaccineType); }
}

lhm/model/Consultation.java
Explanation: Cost = hourly rate x minutes / 60.
package lhm.model;

/** baseCost is the HOURLY rate; the cost is pro-rata for the duration. */
public class Consultation extends TreatmentItem {
    private final int durationMinutes;

    public Consultation(String itemId, String description, Money hourlyRate, int durationMinutes) {
        super(itemId, description, hourlyRate);
        this.durationMinutes = durationMinutes;
    }

    public int getDurationMinutes() { return durationMinutes; }
    @Override public ItemType getType() { return ItemType.CONSULTATION; }
    @Override public Money calculateCost() { return getBaseCost().times(durationMinutes / 60.0); }
}

lhm/model/CheckUp.java
Explanation: Cost = base.
package lhm.model;

public class CheckUp extends TreatmentItem {
    private final String checkType;

    public CheckUp(String itemId, String description, Money baseCost, String checkType) {
        super(itemId, description, baseCost);
        this.checkType = checkType;
    }

    public String getCheckType() { return checkType; }
    @Override public ItemType getType() { return ItemType.CHECKUP; }
    @Override public Money calculateCost() { return getBaseCost(); }
}

lhm/model/Medicine.java
Explanation: Cost = unit price x quantity; substance = active ingredient (allergy check).
package lhm.model;

import java.util.List;

/** baseCost is the price per unit (tablet, dose...); cost = price x quantity. */
public class Medicine extends TreatmentItem {
    private final String dosage;
    private final String form;
    private final String ingredient;
    private final int quantity;

    public Medicine(String itemId, String description, Money unitCost, String dosage,
                    String form, String ingredient, int quantity) {
        super(itemId, description, unitCost);
        this.dosage = dosage;
        this.form = form;
        this.ingredient = ingredient;
        this.quantity = quantity;
    }

    public String getDosage() { return dosage; }
    public String getForm() { return form; }
    public String getIngredient() { return ingredient; }
    public int getQuantity() { return quantity; }

    @Override public ItemType getType() { return ItemType.MEDICINE; }
    @Override public Money calculateCost() { return getBaseCost().times(quantity); }
    @Override public List<String> getSubstances() { return List.of(ingredient); }
}

lhm/model/ExternalProvider.java
Explanation: Other hospital with an additional charge (BR4); INV-15 charge >= 0.
package lhm.model;

import lhm.ocl.Ocl;

/** Another hospital / medical centre whose services carry an additional charge (BR4). */
public class ExternalProvider {
    private final String providerName;
    private final Money additionalCharge;

    public ExternalProvider(String providerName, Money additionalCharge) {
        Ocl.pre(additionalCharge != null && !additionalCharge.isNegative(), "INV-15",
                "context ExternalProvider inv: self.additionalCharge >= 0");
        this.providerName = providerName;
        this.additionalCharge = additionalCharge;
    }

    public String getProviderName() { return providerName; }
    public Money getCharge() { return additionalCharge; }
}

lhm/model/Insurer.java
Explanation: Insurance company: issues policies and validates them (stand-in for the insurer web service).
package lhm.model;

import java.util.*;

/** An insurance company; issues many policies (multiplicity 0..*). */
public class Insurer {
    private final String insurerId;
    private final String name;
    private final Map<String, InsurancePolicy> policies = new LinkedHashMap<>();
    private final Set<String> revoked = new HashSet<>();

    public Insurer(String insurerId, String name) {
        this.insurerId = insurerId;
        this.name = name;
    }

    public InsurancePolicy issuePolicy(String policyNo, Money coverLimit, double surchargeRate,
                                       Set<ItemType> surchargedTypes) {
        InsurancePolicy p = new InsurancePolicy(policyNo, this, coverLimit, surchargeRate, surchargedTypes);
        policies.put(policyNo, p);
        return p;
    }

    public void revokePolicy(String policyNo) { revoked.add(policyNo); }

    /** Stand-in for the insurer web service call (UC-01 step 9). */
    public boolean validatePolicy(String policyNo) {
        return policies.containsKey(policyNo) && !revoked.contains(policyNo);
    }

    public String getInsurerId() { return insurerId; }
    public String getName() { return name; }
}

lhm/model/InsurancePolicy.java
Explanation: Insurance rules live here (BR3): calculateCover() and getSurcharge() depend on the item type; INV-09 on limits.
package lhm.model;

import lhm.ocl.Ocl;

import java.util.Collections;
import java.util.EnumSet;
import java.util.Set;

/** Holds the insurance rules (BR3): cover limit and surcharge per treatment type. */
public class InsurancePolicy {
    private final String policyNo;
    private final Insurer insurer;
    private final Money coverLimit;
    private final double surchargeRate;
    private final Set<ItemType> surchargedTypes;

    InsurancePolicy(String policyNo, Insurer insurer, Money coverLimit, double surchargeRate,
                    Set<ItemType> surchargedTypes) {
        Ocl.pre(coverLimit != null && !coverLimit.isNegative() && surchargeRate >= 0 && surchargeRate <= 1,
                "INV-09",
                "context InsurancePolicy inv: self.coverLimit >= 0 and self.surchargeRate >= 0 and self.surchargeRate <= 1");
        this.policyNo = policyNo;
        this.insurer = insurer;
        this.coverLimit = coverLimit;
        this.surchargeRate = surchargeRate;
        this.surchargedTypes = surchargedTypes.isEmpty()
                ? EnumSet.noneOf(ItemType.class) : EnumSet.copyOf(surchargedTypes);
    }

    /** Amount of an item's cost the insurer pays (never more than the item cost or the limit). */
    public Money calculateCover(Money cost, ItemType type) {
        Money cover = cost.min(coverLimit);
        Ocl.post(cover.compareTo(cost) <= 0, "OP-04c",
                "context InsurancePolicy::calculateCover(cost, t) post: result <= cost");
        return cover;
    }

    /** Surcharge the client pays on top, depending on the treatment type. */
    public Money getSurcharge(Money cost, ItemType type) {
        return surchargedTypes.contains(type) ? cost.times(surchargeRate) : Money.ZERO;
    }

    public boolean isValid() { return insurer.validatePolicy(policyNo); }

    public String getPolicyNo() { return policyNo; }
    public Insurer getInsurer() { return insurer; }
    public Money getCoverLimit() { return coverLimit; }
    public double getSurchargeRate() { return surchargeRate; }
    public Set<ItemType> getSurchargedTypes() { return Collections.unmodifiableSet(surchargedTypes); }
}

lhm/model/Prescription.java
Explanation: At least one medicine (INV-10); suspend()/cancel() with OCL pre/post.
package lhm.model;

import lhm.ocl.Ocl;

import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/** A prescription of at least one medicine; a practitioner may suspend or cancel it at any time. */
public class Prescription {
    private final String prescriptionId;
    private final LocalDate issueDate;
    private final List<Medicine> medicines;
    private PrescriptionStatus status = PrescriptionStatus.ACTIVE;

    public Prescription(String prescriptionId, LocalDate issueDate, List<Medicine> medicines) {
        Ocl.pre(medicines != null && !medicines.isEmpty(), "INV-10",
                "context Prescription inv: self.medicines->size() >= 1");
        this.prescriptionId = prescriptionId;
        this.issueDate = issueDate;
        this.medicines = new ArrayList<>(medicines);
    }

    public void suspend() {
        Ocl.pre(status == PrescriptionStatus.ACTIVE, "OP-10a",
                "context Prescription::suspend() pre: self.status = PrescriptionStatus::ACTIVE");
        status = PrescriptionStatus.SUSPENDED;
        Ocl.post(status == PrescriptionStatus.SUSPENDED, "OP-10b",
                "context Prescription::suspend() post: self.status = PrescriptionStatus::SUSPENDED");
    }

    public void cancel() {
        Ocl.pre(status != PrescriptionStatus.CANCELLED, "OP-10c",
                "context Prescription::cancel() pre: self.status <> PrescriptionStatus::CANCELLED");
        status = PrescriptionStatus.CANCELLED;
        Ocl.post(status == PrescriptionStatus.CANCELLED, "OP-10d",
                "context Prescription::cancel() post: self.status = PrescriptionStatus::CANCELLED");
    }

    public boolean isActive() { return status == PrescriptionStatus.ACTIVE; }

    public String getPrescriptionId() { return prescriptionId; }
    public LocalDate getIssueDate() { return issueDate; }
    public PrescriptionStatus getStatus() { return status; }
    public List<Medicine> getMedicines() { return Collections.unmodifiableList(medicines); }
}

lhm/model/RepeatPrescription.java
Explanation: generateNext() produces the next issue and moves nextDueDate forward by the interval.
package lhm.model;

import lhm.ocl.Ocl;

import java.time.LocalDate;
import java.util.List;

/** A prescription that automatically produces its next issue every repeatInterval days. */
public class RepeatPrescription extends Prescription {
    private final int repeatInterval;
    private LocalDate nextDueDate;
    private int issuedCount = 0;

    public RepeatPrescription(String id, LocalDate issueDate, List<Medicine> medicines, int repeatInterval) {
        super(id, issueDate, medicines);
        Ocl.pre(repeatInterval > 0, "OP-11a",
                "context RepeatPrescription::RepeatPrescription(..., interval) pre: interval > 0");
        this.repeatInterval = repeatInterval;
        this.nextDueDate = issueDate.plusDays(repeatInterval);
    }

    /** Produces the next issue and moves nextDueDate forward by repeatInterval days. */
    public Prescription generateNext() {
        Ocl.pre(isActive(), "OP-11b", "context RepeatPrescription::generateNext() pre: self.isActive()");
        LocalDate before = nextDueDate;
        issuedCount++;
        Prescription next = new Prescription(getPrescriptionId() + "-R" + issuedCount, before, getMedicines());
        nextDueDate = before.plusDays(repeatInterval);
        Ocl.post(nextDueDate.equals(before.plusDays(repeatInterval)) && next.isActive(), "OP-11c",
                "context RepeatPrescription::generateNext() post: self.nextDueDate = self.nextDueDate@pre + self.repeatInterval and result.isActive()");
        return next;
    }

    public int getRepeatInterval() { return repeatInterval; }
    public LocalDate getNextDueDate() { return nextDueDate; }
}

lhm/model/Invoice.java
Explanation: Who pays and how much; pay() allowed once.
package lhm.model;

import lhm.ocl.Ocl;

/** Records who pays (client or insurer) and how much. */
public class Invoice {
    private final String invoiceId;
    private final Money amount;
    private final PayerType payer;
    private final InsurancePolicy policy;     // multiplicity 0..1
    private boolean paid;

    public Invoice(String invoiceId, Money amount, PayerType payer, InsurancePolicy policy) {
        this.invoiceId = invoiceId;
        this.amount = amount;
        this.payer = payer;
        this.policy = policy;
    }

    public void pay() {
        Ocl.pre(!paid, "OP-14a", "context Invoice::pay() pre: self.paid = false");
        paid = true;
        Ocl.post(paid, "OP-14b", "context Invoice::pay() post: self.paid = true");
    }

    public String getInvoiceId() { return invoiceId; }
    public Money getAmount() { return amount; }
    public PayerType getPayer() { return payer; }
    public InsurancePolicy getPolicy() { return policy; }
    public boolean isPaid() { return paid; }
}

lhm/model/TreatmentCourse.java
Explanation: Core class of UC-01. Holds items, practitioners, providers, prescriptions; estimateCost() (polymorphism, BR3, BR4); agree() (BR1); changeDuration() (BR2); complete(); cancel(); restart() (BR5). All state changes are guarded by OCL pre/post conditions and all invariants are re-checked after each change.
package lhm.model;

import lhm.ocl.Ocl;

import java.time.LocalDate;
import java.util.*;

/**
 * Central entity of UC-01 "Start Treatment Course".
 * Business rules BR1-BR5 are enforced through OCL pre/post conditions and invariants.
 */
public class TreatmentCourse {

    /** BR5: additional fee when an existing treatment is re-started. */
    public static final Money RESTART_FEE = Money.of(75.00);

    private final String courseId;
    private final Patient patient;                       // 1
    private final Practitioner contact;                  // exactly 1 contact practitioner
    private final List<Practitioner> involved = new ArrayList<>();   // further surgeons / consultants
    private final List<TreatmentItem> items = new ArrayList<>();     // 1..* once active (composition)
    private final List<ExternalProvider> providers = new ArrayList<>();
    private final List<Prescription> prescriptions = new ArrayList<>();
    private final List<String> overrideReasons = new ArrayList<>();
    private final Appointment appointment;               // 0..1

    private LocalDate startDate;
    private LocalDate completionDate;
    private int plannedDuration;                         // days
    private Money estimatedCost;
    private Money finalCost;
    private Money coverAmount = Money.ZERO;
    private boolean agreed;
    private CourseStatus status = CourseStatus.PROPOSED;

    public TreatmentCourse(String courseId, Patient patient, Practitioner contact,
                           Appointment appointment, int plannedDuration) {
        Ocl.pre(patient != null, "OP-02a",
                "context TreatmentCourse::TreatmentCourse(p, c, a, d) pre: not p.oclIsUndefined()");
        Ocl.pre(contact != null, "INV-03",
                "context TreatmentCourse inv: not self.contact.oclIsUndefined()   -- multiplicity 1");
        Ocl.pre(plannedDuration > 0, "INV-04",
                "context TreatmentCourse inv: self.plannedDuration > 0");
        Ocl.pre(appointment == null || appointment.getCourse() == null, "OP-13e",
                "context Appointment::linkCourse(c) pre: self.course->isEmpty()   -- multiplicity 0..1");
        this.courseId = courseId;
        this.patient = patient;
        this.contact = contact;
        this.appointment = appointment;
        this.plannedDuration = plannedDuration;
        patient.addCourse(this);
        if (appointment != null) {
            appointment.linkCourse(this);
        }
        Ocl.post(patient.getCourses().contains(this) && status == CourseStatus.PROPOSED, "OP-02b",
                "post: patient.courses->includes(self) and self.status = CourseStatus::PROPOSED");
        checkInvariants();
    }

    /** All class invariants - checked at the end of every state-changing operation. */
    private void checkInvariants() {
        Ocl.inv(contact != null, "INV-03",
                "context TreatmentCourse inv: not self.contact.oclIsUndefined()");
        Ocl.inv(plannedDuration > 0, "INV-04",
                "context TreatmentCourse inv: self.plannedDuration > 0");
        Ocl.inv(status != CourseStatus.ACTIVE || agreed, "INV-05",
                "context TreatmentCourse inv: self.status = CourseStatus::ACTIVE implies self.agreed = true");
        Ocl.inv(status != CourseStatus.ACTIVE || !items.isEmpty(), "INV-06",
                "context TreatmentCourse inv: self.status = CourseStatus::ACTIVE implies self.items->size() >= 1");
        Ocl.inv(estimatedCost == null || !estimatedCost.isNegative(), "INV-07",
                "context TreatmentCourse inv: self.estimatedCost->notEmpty() implies self.estimatedCost >= 0");
        Ocl.inv(completionDate == null || (startDate != null && !completionDate.isBefore(startDate)), "INV-08",
                "context TreatmentCourse inv: self.completionDate->notEmpty() implies self.completionDate >= self.startDate");
    }

    private boolean isOpen() {
        return status == CourseStatus.PROPOSED || status == CourseStatus.ACTIVE;
    }

    // ------------------------------------------------------------------ items

    /** Allergies of the patient that clash with the substances of the given item. */
    public List<String> findAllergyConflicts(TreatmentItem item) {
        List<String> conflicts = new ArrayList<>();
        for (String s : item.getSubstances()) {
            if (patient.getMedicalRecord().hasAllergy(s)) conflicts.add(s);
        }
        return conflicts;
    }

    /** Adds an item; rejected when it clashes with a recorded allergy (A2). */
    public void addItem(TreatmentItem item) {
        Ocl.pre(isOpen(), "OP-03b",
                "context TreatmentCourse::addItem(i) pre: self.status = CourseStatus::PROPOSED or self.status = CourseStatus::ACTIVE");
        Ocl.pre(item != null, "OP-03c", "context TreatmentCourse::addItem(i) pre: not i.oclIsUndefined()");
        List<String> conflicts = findAllergyConflicts(item);
        if (!conflicts.isEmpty()) {
            throw new AllergyConflictException(conflicts.get(0),
                    "context TreatmentCourse::addItem(i) pre: i.substances->forAll(s | not self.patient.medicalRecord.allergies->includes(s))");
        }
        doAdd(item);
    }

    /** Practitioner override of an allergy warning; the reason is recorded (A2). */
    public void addItemWithOverride(TreatmentItem item, String reason) {
        Ocl.pre(isOpen(), "OP-03b",
                "context TreatmentCourse::addItem(i) pre: self.status = CourseStatus::PROPOSED or self.status = CourseStatus::ACTIVE");
        Ocl.pre(item != null, "OP-03c", "context TreatmentCourse::addItem(i) pre: not i.oclIsUndefined()");
        Ocl.pre(reason != null && !reason.isBlank(), "OP-03d",
                "context TreatmentCourse::addItemWithOverride(i, reason) pre: reason->notEmpty() and reason.size() > 0");
        overrideReasons.add(reason);
        doAdd(item);
    }

    private void doAdd(TreatmentItem item) {
        int sizeBefore = items.size();
        items.add(item);
        Ocl.post(items.contains(item) && items.size() == sizeBefore + 1, "OP-03e",
                "context TreatmentCourse::addItem(i) post: self.items->includes(i) and self.items->size() = self.items@pre->size() + 1");
        checkInvariants();
    }

    public void addExternalProvider(ExternalProvider p) {
        Ocl.pre(isOpen(), "OP-03b",
                "context TreatmentCourse::addExternalProvider(p) pre: status is PROPOSED or ACTIVE");
        providers.add(p);
    }

    public void involve(Practitioner p) {
        Ocl.pre(p != null && p != contact && !involved.contains(p), "OP-02c",
                "context TreatmentCourse::involve(p) pre: p <> self.contact and not self.involved->includes(p)");
        involved.add(p);
        Ocl.post(involved.contains(p), "OP-02d",
                "context TreatmentCourse::involve(p) post: self.involved->includes(p)");
    }

    // ------------------------------------------------------------------- cost

    /**
     * Estimates the cost the client has to pay (BR1, BR3, BR4).
     * Polymorphism: each item computes its own cost via calculateCost().
     */
    public Money estimateCost() {
        Ocl.pre(isOpen(), "OP-04a",
                "context TreatmentCourse::estimateCost() pre: self.status = CourseStatus::PROPOSED or self.status = CourseStatus::ACTIVE");
        Ocl.pre(!items.isEmpty(), "OP-04b",
                "context TreatmentCourse::estimateCost() pre: self.items->notEmpty()");

        InsurancePolicy policy = patient.getValidPolicy().orElse(null);   // A4: invalid policy => self-paying
        Money gross = Money.ZERO;
        Money surcharge = Money.ZERO;
        Money cover = Money.ZERO;
        for (TreatmentItem item : items) {
            Money cost = item.calculateCost();                            // polymorphic call
            gross = gross.plus(cost);
            if (policy != null) {
                surcharge = surcharge.plus(policy.getSurcharge(cost, item.getType()));
                cover = cover.plus(policy.calculateCover(cost, item.getType()));
            }
        }
        if (policy != null) {
            cover = cover.min(policy.getCoverLimit());
        }
        Money external = Money.ZERO;
        for (ExternalProvider p : providers) {
            external = external.plus(p.getCharge());                      // BR4
        }
        Money result = gross.plus(surcharge).plus(external).minus(cover);
        this.coverAmount = cover;
        this.estimatedCost = result;
        Ocl.post(!result.isNegative() && result.equals(estimatedCost), "OP-04d",
                "context TreatmentCourse::estimateCost() post: result = self.items->collect(calculateCost())->sum() + surcharges + self.providers->collect(additionalCharge)->sum() - cover and result >= 0");
        checkInvariants();
        return result;
    }

    // -------------------------------------------------------------- life-cycle

    public void agree() { agree(LocalDate.now()); }

    /** BR1: the client agrees the estimate at the start; the course becomes ACTIVE. */
    public void agree(LocalDate start) {
        Ocl.pre(status == CourseStatus.PROPOSED && estimatedCost != null, "OP-05a",
                "context TreatmentCourse::agree() pre: self.status = CourseStatus::PROPOSED and self.estimatedCost->notEmpty()");
        this.agreed = true;
        this.status = CourseStatus.ACTIVE;
        this.startDate = start;
        Ocl.post(status == CourseStatus.ACTIVE && agreed && startDate != null, "OP-05b",
                "context TreatmentCourse::agree() post: self.status = CourseStatus::ACTIVE and self.agreed = true and self.startDate->notEmpty()");
        checkInvariants();
    }

    /** BR2: the planned duration may be set to any positive value and changed at any time. */
    public void changeDuration(int days) {
        Ocl.pre(days > 0 && isOpen(), "OP-06a",
                "context TreatmentCourse::changeDuration(d) pre: d > 0 and (self.status = CourseStatus::PROPOSED or self.status = CourseStatus::ACTIVE)");
        this.plannedDuration = days;
        Ocl.post(plannedDuration == days, "OP-06b",
                "context TreatmentCourse::changeDuration(d) post: self.plannedDuration = d");
        checkInvariants();
    }

    public void complete(Money finalCost) { complete(finalCost, LocalDate.now()); }

    /** Records final cost and completion date; adds the items to the patient's history. */
    public void complete(Money finalCost, LocalDate date) {
        Ocl.pre(status == CourseStatus.ACTIVE && finalCost != null && !finalCost.isNegative()
                        && !date.isBefore(startDate), "OP-07a",
                "context TreatmentCourse::complete(f, d) pre: self.status = CourseStatus::ACTIVE and f >= 0 and d >= self.startDate");
        this.finalCost = finalCost;
        this.completionDate = date;
        this.status = CourseStatus.COMPLETED;
        for (TreatmentItem item : items) {
            patient.getMedicalRecord().recordTreatment(item.getType(), date, item.getDescription());
        }
        Ocl.post(status == CourseStatus.COMPLETED && this.finalCost.equals(finalCost) && completionDate != null,
                "OP-07b",
                "context TreatmentCourse::complete(f, d) post: self.status = CourseStatus::COMPLETED and self.finalCost = f and self.completionDate->notEmpty()");
        checkInvariants();
    }

    /** A5 / long-term course cancelled by practitioner or client. No fee is charged. */
    public void cancel() {
        Ocl.pre(isOpen(), "OP-08a",
                "context TreatmentCourse::cancel() pre: self.status = CourseStatus::PROPOSED or self.status = CourseStatus::ACTIVE");
        this.status = CourseStatus.CANCELLED;
        Ocl.post(status == CourseStatus.CANCELLED, "OP-08b",
                "context TreatmentCourse::cancel() post: self.status = CourseStatus::CANCELLED");
        checkInvariants();
    }

    public Money restart() { return restart(LocalDate.now()); }

    /** BR5: re-starting an existing (cancelled) treatment adds a fee to the estimate. */
    public Money restart(LocalDate start) {
        Ocl.pre(status == CourseStatus.CANCELLED && estimatedCost != null, "OP-09a",
                "context TreatmentCourse::restart() pre: self.status = CourseStatus::CANCELLED and self.estimatedCost->notEmpty()");
        Money before = estimatedCost;
        this.estimatedCost = before.plus(RESTART_FEE);
        this.agreed = true;
        this.status = CourseStatus.ACTIVE;
        if (startDate == null) startDate = start;
        Ocl.post(status == CourseStatus.ACTIVE && estimatedCost.equals(before.plus(RESTART_FEE)), "OP-09b",
                "context TreatmentCourse::restart() post: self.status = CourseStatus::ACTIVE and self.estimatedCost = self.estimatedCost@pre + TreatmentCourse::RESTART_FEE");
        checkInvariants();
        return RESTART_FEE;
    }

    // ----------------------------------------------------------- prescriptions

    /** Creates a repeat prescription from the Medicine items of this course. */
    public RepeatPrescription generateRepeatPrescription(String prescriptionId, int intervalDays, LocalDate issueDate) {
        Ocl.pre(status == CourseStatus.ACTIVE, "OP-12a",
                "context TreatmentCourse::generateRepeatPrescription(...) pre: self.status = CourseStatus::ACTIVE");
        List<Medicine> medicines = new ArrayList<>();
        for (TreatmentItem item : items) {
            if (item instanceof Medicine m) medicines.add(m);
        }
        Ocl.pre(!medicines.isEmpty(), "OP-12b",
                "context TreatmentCourse::generateRepeatPrescription(...) pre: self.items->exists(i | i.oclIsKindOf(Medicine))");
        RepeatPrescription rx = new RepeatPrescription(prescriptionId, issueDate, medicines, intervalDays);
        prescriptions.add(rx);
        Ocl.post(prescriptions.contains(rx) && rx.isActive(), "OP-12c",
                "context TreatmentCourse::generateRepeatPrescription(...) post: self.prescriptions->includes(result) and result.isActive()");
        return rx;
    }

    // ----------------------------------------------------------------- queries

    public List<Practitioner> getAllPractitioners() {
        List<Practitioner> all = new ArrayList<>();
        all.add(contact);
        all.addAll(involved);
        return all;
    }

    public String getCourseId() { return courseId; }
    public Patient getPatient() { return patient; }
    public Practitioner getContact() { return contact; }
    public Appointment getAppointment() { return appointment; }
    public List<Practitioner> getInvolved() { return Collections.unmodifiableList(involved); }
    public List<TreatmentItem> getItems() { return Collections.unmodifiableList(items); }
    public List<ExternalProvider> getProviders() { return Collections.unmodifiableList(providers); }
    public List<Prescription> getPrescriptions() { return Collections.unmodifiableList(prescriptions); }
    public List<String> getOverrideReasons() { return Collections.unmodifiableList(overrideReasons); }
    public LocalDate getStartDate() { return startDate; }
    public LocalDate getCompletionDate() { return completionDate; }
    public int getPlannedDuration() { return plannedDuration; }
    public Money getEstimatedCost() { return estimatedCost; }
    public Money getFinalCost() { return finalCost; }
    public Money getCoverAmount() { return coverAmount; }
    public boolean isAgreed() { return agreed; }
    public CourseStatus getStatus() { return status; }

    @Override public String toString() {
        return courseId + " [" + status + "] patient=" + patient.getName()
                + " contact=" + contact.getName() + " items=" + items.size()
                + " estimate=" + estimatedCost + " duration=" + plannedDuration + "d";
    }
}

Package lhm.notification
lhm/notification/MessageSender.java
Explanation: Bridge IMPLEMENTOR interface: deliver(recipient, message).
package lhm.notification;

import lhm.model.Person;

/** Bridge pattern - IMPLEMENTOR: the primitive delivery operation. */
public interface MessageSender {
    void deliver(Person recipient, String message);
    String channelName();
}

lhm/notification/SimulatedSender.java
Explanation: Shared behaviour of the two simulated gateways (address pre-condition + outbox log). No real network I/O so the code is testable and energy-efficient.
package lhm.notification;

import lhm.model.Person;
import lhm.ocl.Ocl;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/** Shared behaviour of the simulated gateways: address check + an outbox log (no real network I/O). */
public abstract class SimulatedSender implements MessageSender {
    private final List<String> outbox = new ArrayList<>();

    protected abstract String addressOf(Person recipient);

    @Override
    public void deliver(Person recipient, String message) {
        String address = addressOf(recipient);
        Ocl.pre(address != null && !address.isBlank(), "OP-17a",
                "context MessageSender::deliver(r, m) pre: r.address(channel)->notEmpty()");
        outbox.add(channelName() + " to " + address + ": " + message);
    }

    public List<String> getOutbox() { return Collections.unmodifiableList(outbox); }
}

lhm/notification/EmailSender.java
Explanation: ConcreteImplementorA - uses the e-mail address.
package lhm.notification;

import lhm.model.Person;

/** ConcreteImplementorA - e-mail via (simulated) SMTP server. */
public class EmailSender extends SimulatedSender {
    @Override protected String addressOf(Person r) { return r.getEmail(); }
    @Override public String channelName() { return "EMAIL"; }
}

lhm/notification/SMSSender.java
Explanation: ConcreteImplementorB - uses the phone number.
package lhm.notification;

import lhm.model.Person;

/** ConcreteImplementorB - SMS via (simulated) gateway. */
public class SMSSender extends SimulatedSender {
    @Override protected String addressOf(Person r) { return r.getContactNumber(); }
    @Override public String channelName() { return "SMS"; }
}

lhm/notification/Notification.java
Explanation: Bridge ABSTRACTION. Holds the bridge (sender, INV-11) and a final template method send().
package lhm.notification;

import lhm.model.Person;
import lhm.ocl.Ocl;

import java.time.LocalDateTime;

/** Bridge pattern - ABSTRACTION. Holds the bridge (sender) and uses a template method for send(). */
public abstract class Notification {
    private final MessageSender sender;          // the bridge, multiplicity 1
    private LocalDateTime sentOn;

    protected Notification(MessageSender sender) {
        Ocl.pre(sender != null, "INV-11",
                "context Notification inv: not self.sender.oclIsUndefined()   -- multiplicity 1");
        this.sender = sender;
    }

    /** Message content is decided by the refined abstractions. */
    protected abstract String composeMessage(Person recipient);

    /** Template method: compose, then delegate delivery to the implementor. */
    public final void send(Person recipient) {
        sender.deliver(recipient, composeMessage(recipient));
        sentOn = LocalDateTime.now();
        Ocl.post(sentOn != null, "OP-17b", "context Notification::send(r) post: self.sentOn->notEmpty()");
    }

    public LocalDateTime getSentOn() { return sentOn; }
    public MessageSender getSender() { return sender; }
}

lhm/notification/AppointmentNotification.java
Explanation: RefinedAbstraction: appointment text.
package lhm.notification;

import lhm.model.Appointment;
import lhm.model.Person;

/** RefinedAbstraction: appointment confirmation. */
public class AppointmentNotification extends Notification {
    private final Appointment appointment;

    public AppointmentNotification(MessageSender sender, Appointment appointment) {
        super(sender);
        this.appointment = appointment;
    }

    @Override protected String composeMessage(Person r) {
        return "Dear " + r.getName() + ", your appointment " + appointment.getAppointmentId()
                + " on " + appointment.getDateTime() + " is " + appointment.getStatus() + ".";
    }
}

lhm/notification/TreatmentUpdateNotification.java
Explanation: RefinedAbstraction: treatment status change text (patient and practitioners).
package lhm.notification;

import lhm.model.Person;
import lhm.model.TreatmentCourse;

/** RefinedAbstraction: treatment status change (sent to patient and practitioners). */
public class TreatmentUpdateNotification extends Notification {
    private final TreatmentCourse course;
    private final String event;

    public TreatmentUpdateNotification(MessageSender sender, TreatmentCourse course, String event) {
        super(sender);
        this.course = course;
        this.event = event;
    }

    @Override protected String composeMessage(Person r) {
        return "Dear " + r.getName() + ", treatment " + course.getCourseId() + " for "
                + course.getPatient().getName() + ": " + event + ".";
    }
}

lhm/notification/PrescriptionNotification.java
Explanation: RefinedAbstraction: prescription ready for collection.
package lhm.notification;

import lhm.model.Person;
import lhm.model.Prescription;

/** RefinedAbstraction: prescription ready for collection at any surgery. */
public class PrescriptionNotification extends Notification {
    private final Prescription prescription;

    public PrescriptionNotification(MessageSender sender, Prescription prescription) {
        super(sender);
        this.prescription = prescription;
    }

    @Override protected String composeMessage(Person r) {
        return "Dear " + r.getName() + ", prescription " + prescription.getPrescriptionId()
                + " is ready for collection at any LHM surgery.";
    }
}

lhm/notification/GeneralNotification.java
Explanation: RefinedAbstraction: free text for LHMSystem.sendNotification().
package lhm.notification;

import lhm.model.Person;

/** RefinedAbstraction: free-text message (LHMSystem.sendNotification). */
public class GeneralNotification extends Notification {
    private final String text;

    public GeneralNotification(MessageSender sender, String text) {
        super(sender);
        this.text = text;
    }

    @Override protected String composeMessage(Person r) { return "Dear " + r.getName() + ", " + text; }
}

Package lhm.service
lhm/service/NotFoundException.java
Explanation: Raised when an id passed to the facade does not exist.
package lhm.service;

/** Raised when an id given to the facade does not exist. */
public class NotFoundException extends RuntimeException {
    public NotFoundException(String what, String id) { super(what + " not found: " + id); }
}

lhm/service/LHMSystem.java
Explanation: System class / Facade. Public operations from the Assignment 1 class diagram: registerPatient, bookAppointment, startTreatmentCourse, getPatientHistory, checkAllergies, allocatePractitioner, addTreatmentItem, estimateCost, agreeEstimate, changeDuration, completeTreatment, cancel/restartTreatment, generateRepeatPrescription, suspend/cancelPrescription, sendNotification, listTreatmentCourses. It orchestrates the domain objects and sends notifications through the Bridge.
package lhm.service;

import lhm.model.*;
import lhm.notification.*;
import lhm.ocl.Ocl;

import java.time.Clock;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.*;

/**
 * System class / Facade: the single entry point for UC-01 "Start Treatment Course".
 * UI and web-service code call only this class, never the domain classes directly.
 */
public class LHMSystem {

    public enum AppointmentType { WALK_IN, ONLINE }

    private final Clock clock;
    private final Map<String, Patient> patients = new LinkedHashMap<>();
    private final List<Practitioner> practitioners = new ArrayList<>();
    private final Map<String, Appointment> appointments = new LinkedHashMap<>();
    private final Map<String, TreatmentCourse> courses = new LinkedHashMap<>();
    private final Map<String, Prescription> prescriptions = new LinkedHashMap<>();
    private final List<Invoice> invoices = new ArrayList<>();
    private final Map<Channel, MessageSender> senders = new EnumMap<>(Channel.class);
    private int patientSeq, appointmentSeq, courseSeq, prescriptionSeq, invoiceSeq;

    public LHMSystem() { this(Clock.systemDefaultZone()); }
    public LHMSystem(Clock clock) { this.clock = clock; }

    private LocalDate today() { return LocalDate.now(clock); }

    // ------------------------------------------------------------ configuration

    public void registerChannel(Channel channel, MessageSender sender) { senders.put(channel, sender); }
    public void addPractitioner(Practitioner p) { practitioners.add(p); }

    public void addInsurancePolicy(String patientId, InsurancePolicy policy) {
        getPatient(patientId).addPolicy(policy);
    }

    // ------------------------------------------------------------------ patients

    /** UC-01 step 3 / A1: creates a Patient together with an empty MedicalRecord. */
    public Patient registerPatient(String name, String contactNumber, String email, String address,
                                   LocalDate dateOfBirth, Channel preferred) {
        int before = patients.size();
        Patient p = new Patient("P" + (++patientSeq), name, contactNumber, email, address, dateOfBirth);
        p.setPreferredChannel(preferred);
        patients.put(p.getPatientId(), p);
        Ocl.post(patients.size() == before + 1 && p.getMedicalRecord() != null, "OP-01d",
                "context LHMSystem::registerPatient(...) post: self.patients->size() = self.patients@pre->size() + 1 and result.medicalRecord->notEmpty()");
        return p;
    }

    public Optional<Patient> findPatient(String patientId) { return Optional.ofNullable(patients.get(patientId)); }

    public Patient getPatient(String patientId) {
        return findPatient(patientId).orElseThrow(() -> new NotFoundException("Patient", patientId));
    }

    public MedicalRecord getPatientHistory(String patientId) { return getPatient(patientId).getFullHistory(); }

    public String printPatientHistory(String patientId) { return getPatientHistory(patientId).printHistory(); }

    public List<String> checkAllergies(String patientId) { return getPatientHistory(patientId).getAllergies(); }

    // -------------------------------------------------------------- appointments

    public Appointment bookAppointment(String patientId, AppointmentType type, LocalDateTime dateTime) {
        Patient p = getPatient(patientId);
        String id = "A" + (++appointmentSeq);
        Appointment a = (type == AppointmentType.ONLINE)
                ? new OnlineAppointment(id, p, dateTime, "WEB-" + id)
                : new WalkInAppointment(id, p, dateTime, "Desk 1");
        appointments.put(id, a);
        return a;
    }

    public Appointment getAppointment(String id) {
        Appointment a = appointments.get(id);
        if (a == null) throw new NotFoundException("Appointment", id);
        return a;
    }

    // ---------------------------------------------------------- treatment course

    /** First available practitioner with the required specialty (UC-01 step 7, A3). */
    public Practitioner allocatePractitioner(String specialty) {
        Ocl.pre(practitioners.stream().anyMatch(p -> p.getSpecialty().equalsIgnoreCase(specialty) && p.isAvailable()),
                "OP-02e",
                "context LHMSystem::allocatePractitioner(s) pre: self.practitioners->exists(p | p.specialty = s and p.isAvailable())");
        Practitioner chosen = practitioners.stream()
                .filter(p -> p.getSpecialty().equalsIgnoreCase(specialty) && p.isAvailable())
                .findFirst().get();
        Ocl.post(chosen.getSpecialty().equalsIgnoreCase(specialty), "OP-02f",
                "post: result.specialty = s");
        return chosen;
    }

    /** Orchestrates the start of UC-01: allocates the contact practitioner and creates the course. */
    public TreatmentCourse startTreatmentCourse(String patientId, String appointmentId,
                                                String specialty, int plannedDays) {
        Patient p = getPatient(patientId);
        Appointment a = getAppointment(appointmentId);
        Ocl.pre(a.getPatient() == p, "OP-02g",
                "context LHMSystem::startTreatmentCourse(pid, aid, s, d) pre: appointment.patient = patient");
        Practitioner contact = allocatePractitioner(specialty);
        TreatmentCourse c = new TreatmentCourse("C" + (++courseSeq), p, contact, a, plannedDays);
        courses.put(c.getCourseId(), c);
        if (a.getStatus() == AppointmentStatus.BOOKED) a.confirm();
        Ocl.post(c.getStatus() == CourseStatus.PROPOSED && c.getContact().getSpecialty().equalsIgnoreCase(specialty),
                "OP-02h",
                "post: result.status = CourseStatus::PROPOSED and result.contact.specialty = s");
        return c;
    }

    public TreatmentCourse getCourse(String courseId) {
        TreatmentCourse c = courses.get(courseId);
        if (c == null) throw new NotFoundException("TreatmentCourse", courseId);
        return c;
    }

    /** Adds a further surgeon/consultant for complex treatments. */
    public Practitioner addPractitionerToCourse(String courseId, String specialty) {
        TreatmentCourse c = getCourse(courseId);
        Practitioner p = practitioners.stream()
                .filter(x -> x.getSpecialty().equalsIgnoreCase(specialty) && x.isAvailable()
                        && !c.getAllPractitioners().contains(x))
                .findFirst().orElse(null);
        Ocl.pre(p != null, "OP-02i",
                "context LHMSystem::addPractitionerToCourse(cid, s) pre: another available practitioner with specialty s exists");
        c.involve(p);
        return p;
    }

    public void addTreatmentItem(String courseId, TreatmentItem item) { getCourse(courseId).addItem(item); }

    public void addTreatmentItem(String courseId, TreatmentItem item, String overrideReason) {
        getCourse(courseId).addItemWithOverride(item, overrideReason);
    }

    public void addExternalProvider(String courseId, ExternalProvider provider) {
        getCourse(courseId).addExternalProvider(provider);
    }

    public Money estimateCost(String courseId) { return getCourse(courseId).estimateCost(); }

    /** Client agrees: course ACTIVE, patient and practitioners notified (UC-01 steps 11-13). */
    public void agreeEstimate(String courseId) {
        TreatmentCourse c = getCourse(courseId);
        c.agree(today());
        notifyAll(c, "treatment has started");
    }

    /** A5: client declines - course CANCELLED, nothing billed. */
    public void declineEstimate(String courseId) {
        TreatmentCourse c = getCourse(courseId);
        c.cancel();
        notifyPatient(c, "estimate declined, course cancelled");
    }

    public void changeDuration(String courseId, int days) {
        TreatmentCourse c = getCourse(courseId);
        c.changeDuration(days);
        notifyAll(c, "planned duration changed to " + days + " days");
    }

    /** Completes the course and raises the invoice(s) for client and insurer. */
    public Invoice completeTreatment(String courseId, Money finalCost) {
        TreatmentCourse c = getCourse(courseId);
        c.complete(finalCost, today());
        InsurancePolicy policy = c.getPatient().getValidPolicy().orElse(null);
        Invoice clientInvoice = new Invoice("INV" + (++invoiceSeq), finalCost, PayerType.CLIENT, policy);
        invoices.add(clientInvoice);
        if (policy != null && c.getCoverAmount().compareTo(Money.ZERO) > 0) {
            invoices.add(new Invoice("INV" + (++invoiceSeq), c.getCoverAmount(), PayerType.INSURER, policy));
        }
        notifyPatient(c, "treatment completed, final cost " + finalCost);
        return clientInvoice;
    }

    public void cancelTreatment(String courseId) {
        TreatmentCourse c = getCourse(courseId);
        c.cancel();
        notifyAll(c, "treatment cancelled");
    }

    /** Restarts a cancelled course (BR5) and returns the additional fee. */
    public Money restartTreatment(String courseId) {
        TreatmentCourse c = getCourse(courseId);
        Money fee = c.restart(today());
        notifyAll(c, "treatment restarted, restart fee " + fee);
        return fee;
    }

    // ------------------------------------------------------------- prescriptions

    public Prescription generateRepeatPrescription(String courseId, int intervalDays) {
        TreatmentCourse c = getCourse(courseId);
        RepeatPrescription rx = c.generateRepeatPrescription("RX" + (++prescriptionSeq), intervalDays, today());
        prescriptions.put(rx.getPrescriptionId(), rx);
        new PrescriptionNotification(senderFor(c.getPatient().getPreferredChannel()), rx).send(c.getPatient());
        return rx;
    }

    public Prescription getPrescription(String id) {
        Prescription p = prescriptions.get(id);
        if (p == null) throw new NotFoundException("Prescription", id);
        return p;
    }

    public void suspendPrescription(String id) { getPrescription(id).suspend(); }
    public void cancelPrescription(String id) { getPrescription(id).cancel(); }

    // ------------------------------------------------------------- notifications

    /** Free-text notification to a patient (by patientId) or a practitioner (by staffId). */
    public void sendNotification(String recipientId, String message) {
        Person recipient = patients.get(recipientId);
        MessageSender sender = null;
        if (recipient != null) {
            sender = senderFor(((Patient) recipient).getPreferredChannel());
        } else {
            for (Practitioner p : practitioners) {
                if (p.getStaffId().equals(recipientId)) { recipient = p; sender = senderFor(Channel.EMAIL); }
            }
        }
        if (recipient == null) throw new NotFoundException("Recipient", recipientId);
        new GeneralNotification(sender, message).send(recipient);
    }

    private MessageSender senderFor(Channel channel) {
        MessageSender s = senders.get(channel);
        Ocl.pre(s != null, "OP-17c",
                "context LHMSystem::senderFor(c) pre: self.senders->includesKey(c)");
        return s;
    }

    private void notifyPatient(TreatmentCourse c, String event) {
        new TreatmentUpdateNotification(senderFor(c.getPatient().getPreferredChannel()), c, event)
                .send(c.getPatient());
    }

    private void notifyAll(TreatmentCourse c, String event) {
        notifyPatient(c, event);
        for (Practitioner p : c.getAllPractitioners()) {
            new TreatmentUpdateNotification(senderFor(Channel.EMAIL), c, event).send(p);
        }
    }

    // ------------------------------------------------------------------- reports

    /** Full list of treatment courses for the site manager. */
    public List<TreatmentCourse> listTreatmentCourses() {
        return Collections.unmodifiableList(new ArrayList<>(courses.values()));
    }

    public List<Invoice> getInvoices() { return Collections.unmodifiableList(invoices); }
    public List<Practitioner> getPractitioners() { return Collections.unmodifiableList(practitioners); }
}

Package lhm.app
lhm/app/SeedData.java
Explanation: Seed data: 3 practitioners, 1 insurer + policy, 2 patients (Alice - insured, penicillin allergy, prefers SMS; Ben - self-paying, e-mail) with prior history, plus a catalogue of treatment items with known prices.
package lhm.app;

import lhm.model.*;
import lhm.notification.EmailSender;
import lhm.notification.SMSSender;
import lhm.service.LHMSystem;

import java.time.LocalDate;
import java.util.EnumSet;

/** Creates the seed / test data: practitioners, insurer, patients and a catalogue of items. */
public final class SeedData {

    private SeedData() { }

    /** Holder so that tests can inspect the e-mail / SMS outboxes. */
    public static class Seeded {
        public final LHMSystem system;
        public final EmailSender email = new EmailSender();
        public final SMSSender sms = new SMSSender();
        public Patient alice;    // insured, allergic to Penicillin, prefers SMS
        public Patient ben;      // self-paying, prefers e-mail
        public Insurer insurer;
        public InsurancePolicy alicePolicy;
        Seeded(LHMSystem s) { this.system = s; }
    }

    public static Seeded create(LHMSystem system) {
        Seeded s = new Seeded(system);
        system.registerChannel(Channel.EMAIL, s.email);
        system.registerChannel(Channel.SMS, s.sms);

        system.addPractitioner(new Surgeon("S1", "Dr Amelia Hart", "07700900001", "a.hart@lhm.example",
                "London", "Orthopaedics", "Theatre Level 3"));
        system.addPractitioner(new Consultant("S2", "Dr Raj Patel", "07700900002", "r.patel@lhm.example",
                "London", "Cardiology", "Heart Clinic"));
        system.addPractitioner(new Consultant("S3", "Dr Lena Fischer", "07700900003", "l.fischer@lhm.example",
                "London", "Orthopaedics", "Bone Clinic"));

        s.insurer = new Insurer("INS1", "SafeHealth Insurance");
        s.alicePolicy = s.insurer.issuePolicy("SH-1001", Money.of(2000), 0.10,
                EnumSet.of(ItemType.OPERATION, ItemType.MEDICINE));

        s.alice = system.registerPatient("Alice Morgan", "07111111111", "alice@example.com",
                "12 Kew Road, London", LocalDate.of(1985, 4, 12), Channel.SMS);
        s.alice.getMedicalRecord().addAllergy("Penicillin");
        s.alice.getMedicalRecord().recordTreatment(ItemType.VACCINATION, LocalDate.of(2024, 10, 1), "Influenza vaccination");
        s.alice.getMedicalRecord().recordTreatment(ItemType.CHECKUP, LocalDate.of(2025, 3, 5), "Annual check-up");
        system.addInsurancePolicy(s.alice.getPatientId(), s.alicePolicy);

        s.ben = system.registerPatient("Ben Carter", "07222222222", "ben@example.com",
                "5 Mill Lane, London", LocalDate.of(1990, 9, 30), Channel.EMAIL);
        return s;
    }

    // ---- catalogue of treatment items (seed data) ----
    public static Operation kneeArthroscopy() {
        return new Operation("OP1", "Knee arthroscopy", Money.of(1500), "Theatre 2", Money.of(400));   // 1900.00
    }
    public static Consultation orthoConsultation() {
        return new Consultation("CO1", "Orthopaedic consultation", Money.of(120), 30);                 // 60.00
    }
    public static CheckUp annualCheckUp() {
        return new CheckUp("CK1", "Annual check-up", Money.of(80), "General");                        // 80.00
    }
    public static Vaccination fluVaccine() {
        return new Vaccination("VA1", "Influenza vaccination", Money.of(40), "Influenza");            // 40.00
    }
    public static Medicine amoxicillin() {
        return new Medicine("ME1", "Amoxicillin course", Money.of(2.50), "500mg", "tablet", "Penicillin", 21); // 52.50
    }
    public static Medicine ibuprofen() {
        return new Medicine("ME2", "Ibuprofen", Money.of(0.20), "400mg", "tablet", "Ibuprofen", 30);  // 6.00
    }
}

lhm/app/Main.java
Explanation: Console demo of UC-01: main success scenario, allergy alert, decline (A5), restart fee, OCL violation, site-manager list and notification outboxes.
package lhm.app;

import lhm.model.*;
import lhm.service.LHMSystem;
import lhm.service.LHMSystem.AppointmentType;
import lhm.ocl.ConstraintViolationException;

import java.time.LocalDateTime;

/** Console demo of UC-01 "Start Treatment Course" (no GUI required by the brief). */
public class Main {

    public static void main(String[] args) {
        LHMSystem lhm = new LHMSystem();
        SeedData.Seeded seed = SeedData.create(lhm);

        System.out.println("=== SCENARIO 1: Alice (insured, penicillin allergy) - main success scenario ===");
        Patient alice = seed.alice;
        Appointment appt = lhm.bookAppointment(alice.getPatientId(), AppointmentType.ONLINE, LocalDateTime.now().plusDays(1));
        System.out.println("Booked: " + appt.getChannelDescription() + " [" + appt.getStatus() + "]");

        TreatmentCourse course = lhm.startTreatmentCourse(alice.getPatientId(), appt.getAppointmentId(), "Orthopaedics", 30);
        System.out.println("Contact practitioner: " + course.getContact().describeRole() + " - " + course.getContact().getName());
        System.out.println("Appointment now: " + appt.getStatus());
        System.out.println("--- Printed history ---\n" + lhm.printPatientHistory(alice.getPatientId()));
        System.out.println("Allergies: " + lhm.checkAllergies(alice.getPatientId()));

        lhm.addPractitionerToCourse(course.getCourseId(), "Orthopaedics");
        lhm.addTreatmentItem(course.getCourseId(), SeedData.kneeArthroscopy());
        lhm.addTreatmentItem(course.getCourseId(), SeedData.orthoConsultation());
        try {
            lhm.addTreatmentItem(course.getCourseId(), SeedData.amoxicillin());
        } catch (ConstraintViolationException e) {
            System.out.println("ALLERGY ALERT: " + e.getMessage());
        }
        lhm.addTreatmentItem(course.getCourseId(), SeedData.ibuprofen());
        lhm.addExternalProvider(course.getCourseId(), new ExternalProvider("St Mary's Diagnostics", Money.of(150)));

        System.out.println("Estimated cost (client share): " + lhm.estimateCost(course.getCourseId()));
        lhm.changeDuration(course.getCourseId(), 45);
        lhm.agreeEstimate(course.getCourseId());
        System.out.println("Course: " + course);

        Prescription rx = lhm.generateRepeatPrescription(course.getCourseId(), 28);
        System.out.println("Repeat prescription " + rx.getPrescriptionId() + " status " + rx.getStatus());
        lhm.suspendPrescription(rx.getPrescriptionId());
        System.out.println("After suspend: " + rx.getStatus());

        System.out.println("\n=== SCENARIO 2: Ben (self-paying) declines the estimate (A5) ===");
        Appointment walkIn = lhm.bookAppointment(seed.ben.getPatientId(), AppointmentType.WALK_IN, LocalDateTime.now());
        TreatmentCourse c2 = lhm.startTreatmentCourse(seed.ben.getPatientId(), walkIn.getAppointmentId(), "Cardiology", 14);
        lhm.addTreatmentItem(c2.getCourseId(), SeedData.annualCheckUp());
        System.out.println("Estimate: " + lhm.estimateCost(c2.getCourseId()));
        lhm.declineEstimate(c2.getCourseId());
        System.out.println("Status: " + c2.getStatus());
        System.out.println("Restart fee when re-started later (BR5): " + lhm.restartTreatment(c2.getCourseId()));
        System.out.println("Estimate after restart: " + c2.getEstimatedCost());

        System.out.println("\n=== SCENARIO 3: OCL pre-condition violation ===");
        try {
            lhm.changeDuration(course.getCourseId(), -5);
        } catch (ConstraintViolationException e) {
            System.out.println(e.getMessage());
        }

        System.out.println("\n=== Site manager: list of all treatment courses ===");
        lhm.listTreatmentCourses().forEach(c -> System.out.println(c));

        System.out.println("\n=== Notification outboxes (Bridge pattern) ===");
        seed.email.getOutbox().forEach(m -> System.out.println(m));
        seed.sms.getOutbox().forEach(m -> System.out.println(m));
    }
}

Appendix B - Test Code Listing
All test files are in src/test/java/lhm/. The test suite is described in Section 4.
lhm/TestFixtures.java
Explanation: Test data builders (patient, surgeon, course in each state) and the seeded system - removes duplication between tests.
package lhm;

import lhm.app.SeedData;
import lhm.model.*;
import lhm.service.LHMSystem;

import java.time.LocalDate;
import java.time.LocalDateTime;

/** Shared test data builders (seed data for the tests). */
final class TestFixtures {
    static final LocalDate FIXED_START = LocalDate.of(2026, 12, 1);

    private TestFixtures() { }

    static Patient patient(String id) {
        return new Patient(id, "Test Patient", "0700", "t@example.com", "London", LocalDate.of(1990, 1, 1));
    }

    static Surgeon surgeon() {
        return new Surgeon("S9", "Dr Test", "0701", "dr@example.com", "London", "Orthopaedics", "Theatre");
    }

    static TreatmentCourse course(Patient p) {
        return new TreatmentCourse("C-T", p, surgeon(), null, 30);
    }

    /** A PROPOSED course with one 80.00 check-up already estimated. */
    static TreatmentCourse estimatedCourse(Patient p) {
        TreatmentCourse c = course(p);
        c.addItem(SeedData.annualCheckUp());
        c.estimateCost();
        return c;
    }

    static TreatmentCourse activeCourse(Patient p) {
        TreatmentCourse c = estimatedCourse(p);
        c.agree(FIXED_START);
        return c;
    }

    static SeedData.Seeded seeded() { return SeedData.create(new LHMSystem()); }

    static TreatmentCourse startedCourse(SeedData.Seeded s, Patient p, String specialty) {
        Appointment a = s.system.bookAppointment(p.getPatientId(), LHMSystem.AppointmentType.ONLINE, LocalDateTime.now());
        return s.system.startTreatmentCourse(p.getPatientId(), a.getAppointmentId(), specialty, 30);
    }
}

lhm/ModelTest.java
Explanation: 26 unit tests: Money, polymorphic cost, inheritance, Patient/MedicalRecord invariants, insurance policy rules, prescriptions, invoice.
package lhm;

import lhm.app.SeedData;
import lhm.model.*;
import lhm.ocl.ConstraintViolationException;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.util.EnumSet;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/** Unit tests for value objects, inheritance/polymorphism and simple OCL invariants. */
class ModelTest {

    // ---- Money
    @Test void moneyArithmeticIsExact() {
        assertEquals(Money.of("0.30"), Money.of(0.1).plus(Money.of(0.2)));
        assertEquals(Money.of(50), Money.of(80).minus(Money.of(30)));
        assertEquals(Money.of(60), Money.of(120).times(0.5));
        assertEquals(Money.of(5), Money.of(5).min(Money.of(9)));
        assertTrue(Money.of(-1).isNegative());
    }

    // ---- Polymorphism: calculateCost()
    @Test void eachItemTypeCalculatesItsOwnCost() {
        assertEquals(Money.of(1900), SeedData.kneeArthroscopy().calculateCost());
        assertEquals(Money.of(60), SeedData.orthoConsultation().calculateCost());
        assertEquals(Money.of(80), SeedData.annualCheckUp().calculateCost());
        assertEquals(Money.of(40), SeedData.fluVaccine().calculateCost());
        assertEquals(Money.of("52.50"), SeedData.amoxicillin().calculateCost());
    }

    @Test void polymorphicListGivesCorrectTotal() {
        List<TreatmentItem> items = List.of(SeedData.kneeArthroscopy(), SeedData.ibuprofen(), SeedData.annualCheckUp());
        Money total = Money.ZERO;
        for (TreatmentItem i : items) total = total.plus(i.calculateCost());
        assertEquals(Money.of(1986), total);
    }

    @Test void negativeBaseCostViolatesINV14() {
        ConstraintViolationException e = assertThrows(ConstraintViolationException.class,
                () -> new CheckUp("X", "bad", Money.of(-5), "General"));
        assertEquals("INV-14", e.getConstraintName());
    }

    @Test void substancesAreExposedForAllergyChecking() {
        assertEquals(List.of("Penicillin"), SeedData.amoxicillin().getSubstances());
        assertTrue(SeedData.annualCheckUp().getSubstances().isEmpty());
    }

    // ---- Inheritance / polymorphism for people and appointments
    @Test void practitionersDescribeTheirOwnRole() {
        Practitioner s = TestFixtures.surgeon();
        Practitioner c = new Consultant("C1", "Dr C", "1", "c@x", "L", "Cardiology", "Clinic");
        assertEquals("Surgeon (Orthopaedics)", s.describeRole());
        assertEquals("Consultant (Cardiology)", c.describeRole());
        assertTrue(s instanceof Person);
    }

    @Test void appointmentSubclassesDescribeChannel() {
        Patient p = TestFixtures.patient("P1");
        Appointment w = new WalkInAppointment("A1", p, java.time.LocalDateTime.now(), "Desk 1");
        Appointment o = new OnlineAppointment("A2", p, java.time.LocalDateTime.now(), "WEB-1");
        assertTrue(w.getChannelDescription().startsWith("Walk-in"));
        assertTrue(o.getChannelDescription().startsWith("On-line"));
        assertEquals(2, p.getAppointments().size());
    }

    @Test void appointmentConfirmThenConfirmAgainViolatesPrecondition() {
        Patient p = TestFixtures.patient("P1");
        Appointment a = new WalkInAppointment("A1", p, java.time.LocalDateTime.now(), "Desk 1");
        a.confirm();
        assertEquals(AppointmentStatus.CONFIRMED, a.getStatus());
        assertEquals("OP-13b", assertThrows(ConstraintViolationException.class, a::confirm).getConstraintName());
    }

    // ---- Patient / MedicalRecord
    @Test void patientAlwaysHasOneMedicalRecord_INV01() {
        assertNotNull(TestFixtures.patient("P1").getMedicalRecord());
    }

    @Test void patientWithBlankNameIsRejected() {
        assertThrows(ConstraintViolationException.class,
                () -> new Patient("P1", " ", "1", "e", "a", LocalDate.of(1990, 1, 1)));
    }

    @Test void patientBornInFutureIsRejected() {
        assertThrows(ConstraintViolationException.class,
                () -> new Patient("P1", "N", "1", "e", "a", LocalDate.now().plusYears(1)));
    }

    @Test void allergiesAreUniqueIgnoringCase_INV02() {
        MedicalRecord r = TestFixtures.patient("P1").getMedicalRecord();
        r.addAllergy("Penicillin");
        r.addAllergy("penicillin");
        assertEquals(1, r.getAllergies().size());
        assertTrue(r.hasAllergy("PENICILLIN"));
    }

    @Test void blankAllergyViolatesPrecondition() {
        MedicalRecord r = TestFixtures.patient("P1").getMedicalRecord();
        assertThrows(ConstraintViolationException.class, () -> r.addAllergy(""));
    }

    @Test void historyIsFilteredByCategoryAndPeriod() {
        MedicalRecord r = TestFixtures.patient("P1").getMedicalRecord();
        r.recordTreatment(ItemType.VACCINATION, LocalDate.of(2024, 5, 1), "Flu");
        r.recordTreatment(ItemType.VACCINATION, LocalDate.of(2026, 5, 1), "Covid");
        r.recordTreatment(ItemType.CHECKUP, LocalDate.of(2024, 6, 1), "Check");
        List<HistoryEntry> result = r.getTreatments(ItemType.VACCINATION,
                LocalDate.of(2024, 1, 1), LocalDate.of(2024, 12, 31));
        assertEquals(1, result.size());
        assertEquals("Flu", result.get(0).description());
    }

    @Test void historyQueryWithReversedDatesViolatesPrecondition() {
        MedicalRecord r = TestFixtures.patient("P1").getMedicalRecord();
        assertThrows(ConstraintViolationException.class,
                () -> r.getTreatments(ItemType.CHECKUP, LocalDate.of(2026, 1, 1), LocalDate.of(2025, 1, 1)));
    }

    @Test void printedHistoryIsGroupedByCategoryAndYear() {
        MedicalRecord r = TestFixtures.patient("P1").getMedicalRecord();
        assertEquals("(no previous treatments)", r.printHistory());
        r.recordTreatment(ItemType.OPERATION, LocalDate.of(2025, 2, 2), "Hip");
        String text = r.printHistory();
        assertTrue(text.contains("OPERATION") && text.contains("2025") && text.contains("Hip"));
    }

    // ---- Insurance
    @Test void insuredDerivedFromPolicies() {
        SeedData.Seeded s = TestFixtures.seeded();
        assertTrue(s.alice.isInsured());
        assertFalse(s.ben.isInsured());
    }

    @Test void policyCoverAndSurchargeDependOnItemType() {
        InsurancePolicy p = TestFixtures.seeded().alicePolicy;
        assertEquals(Money.of(190), p.getSurcharge(Money.of(1900), ItemType.OPERATION));
        assertEquals(Money.ZERO, p.getSurcharge(Money.of(80), ItemType.CHECKUP));
        assertEquals(Money.of(2000), p.calculateCover(Money.of(5000), ItemType.OPERATION));
        assertEquals(Money.of(80), p.calculateCover(Money.of(80), ItemType.CHECKUP));
    }

    @Test void invalidPolicyParametersViolateINV09() {
        Insurer i = new Insurer("I", "X");
        assertThrows(ConstraintViolationException.class,
                () -> i.issuePolicy("P", Money.of(100), 1.5, EnumSet.noneOf(ItemType.class)));
        assertThrows(ConstraintViolationException.class,
                () -> i.issuePolicy("P", Money.of(-1), 0.1, EnumSet.noneOf(ItemType.class)));
    }

    @Test void revokedPolicyIsNoLongerValid() {
        SeedData.Seeded s = TestFixtures.seeded();
        assertTrue(s.alice.getValidPolicy().isPresent());
        s.insurer.revokePolicy("SH-1001");
        assertTrue(s.alice.getValidPolicy().isEmpty());
    }

    @Test void negativeExternalChargeViolatesINV15() {
        assertThrows(ConstraintViolationException.class, () -> new ExternalProvider("X", Money.of(-1)));
    }

    // ---- Prescriptions
    @Test void prescriptionNeedsAtLeastOneMedicine_INV10() {
        assertThrows(ConstraintViolationException.class,
                () -> new Prescription("RX", LocalDate.now(), List.of()));
    }

    @Test void prescriptionSuspendCancelLifecycle() {
        Prescription p = new Prescription("RX", LocalDate.now(), List.of(SeedData.ibuprofen()));
        assertTrue(p.isActive());
        p.suspend();
        assertEquals(PrescriptionStatus.SUSPENDED, p.getStatus());
        assertThrows(ConstraintViolationException.class, p::suspend);
        p.cancel();
        assertEquals(PrescriptionStatus.CANCELLED, p.getStatus());
        assertThrows(ConstraintViolationException.class, p::cancel);
    }

    @Test void repeatPrescriptionGeneratesNextIssueAndAdvancesDueDate() {
        LocalDate d = LocalDate.of(2026, 1, 1);
        RepeatPrescription r = new RepeatPrescription("RX1", d, List.of(SeedData.ibuprofen()), 28);
        assertEquals(d.plusDays(28), r.getNextDueDate());
        Prescription next = r.generateNext();
        assertEquals(d.plusDays(28), next.getIssueDate());
        assertEquals(d.plusDays(56), r.getNextDueDate());
        assertEquals("RX1-R1", next.getPrescriptionId());
    }

    @Test void suspendedRepeatPrescriptionCannotGenerate() {
        RepeatPrescription r = new RepeatPrescription("RX1", LocalDate.now(), List.of(SeedData.ibuprofen()), 7);
        r.suspend();
        assertThrows(ConstraintViolationException.class, r::generateNext);
    }

    @Test void invoiceCanOnlyBePaidOnce() {
        Invoice inv = new Invoice("I1", Money.of(10), PayerType.CLIENT, null);
        inv.pay();
        assertTrue(inv.isPaid());
        assertThrows(ConstraintViolationException.class, inv::pay);
    }
}

lhm/TreatmentCourseTest.java
Explanation: 26 unit tests of the course: creation invariants, addItem + allergy, cost estimation (self-paying, insured, cap, invalid policy), agree, duration, complete, cancel, restart, practitioners, repeat prescription. Each guard is tested with the exact OCL id.
package lhm;

import lhm.app.SeedData;
import lhm.model.*;
import lhm.ocl.ConstraintViolationException;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;

import static org.junit.jupiter.api.Assertions.*;

/** Unit tests for TreatmentCourse: business rules BR1-BR5 and their OCL constraints. */
class TreatmentCourseTest {

    private static String violated(Runnable r) {
        return assertThrows(ConstraintViolationException.class, r::run).getConstraintName();
    }

    // ---- creation / invariants
    @Test void newCourseIsProposedWithContactAndRegisteredWithPatient() {
        Patient p = TestFixtures.patient("P1");
        TreatmentCourse c = TestFixtures.course(p);
        assertEquals(CourseStatus.PROPOSED, c.getStatus());
        assertFalse(c.isAgreed());
        assertNotNull(c.getContact());
        assertTrue(p.getCourses().contains(c));
    }

    @Test void courseWithoutContactViolatesINV03() {
        assertEquals("INV-03", violated(() ->
                new TreatmentCourse("C", TestFixtures.patient("P1"), null, null, 10)));
    }

    @Test void courseWithNonPositiveDurationViolatesINV04() {
        assertEquals("INV-04", violated(() ->
                new TreatmentCourse("C", TestFixtures.patient("P1"), TestFixtures.surgeon(), null, 0)));
    }

    @Test void appointmentCannotStartTwoCourses_multiplicity_0_1() {
        Patient p = TestFixtures.patient("P1");
        Appointment a = new WalkInAppointment("A1", p, java.time.LocalDateTime.now(), "Desk");
        new TreatmentCourse("C1", p, TestFixtures.surgeon(), a, 10);
        assertEquals("OP-13e", violated(() -> new TreatmentCourse("C2", p, TestFixtures.surgeon(), a, 10)));
    }

    // ---- addItem (OP-03)
    @Test void addItemIncreasesItemCount() {
        TreatmentCourse c = TestFixtures.course(TestFixtures.patient("P1"));
        c.addItem(SeedData.annualCheckUp());
        c.addItem(SeedData.fluVaccine());
        assertEquals(2, c.getItems().size());
    }

    @Test void addItemWithAllergyIsRejected() {
        Patient p = TestFixtures.patient("P1");
        p.getMedicalRecord().addAllergy("Penicillin");
        TreatmentCourse c = TestFixtures.course(p);
        AllergyConflictException e = assertThrows(AllergyConflictException.class, () -> c.addItem(SeedData.amoxicillin()));
        assertEquals("Penicillin", e.getSubstance());
        assertTrue(c.getItems().isEmpty());
    }

    @Test void allergyOverrideRequiresAndRecordsReason() {
        Patient p = TestFixtures.patient("P1");
        p.getMedicalRecord().addAllergy("Penicillin");
        TreatmentCourse c = TestFixtures.course(p);
        assertEquals("OP-03d", violated(() -> c.addItemWithOverride(SeedData.amoxicillin(), " ")));
        c.addItemWithOverride(SeedData.amoxicillin(), "Life-threatening infection, no alternative");
        assertEquals(1, c.getItems().size());
        assertEquals(1, c.getOverrideReasons().size());
    }

    @Test void cannotAddItemToCompletedCourse() {
        TreatmentCourse c = TestFixtures.activeCourse(TestFixtures.patient("P1"));
        c.complete(Money.of(80), TestFixtures.FIXED_START.plusDays(1));
        assertEquals("OP-03b", violated(() -> c.addItem(SeedData.fluVaccine())));
    }

    // ---- estimateCost (OP-04, BR3, BR4)
    @Test void estimateWithoutItemsViolatesPrecondition() {
        TreatmentCourse c = TestFixtures.course(TestFixtures.patient("P1"));
        assertEquals("OP-04b", violated(c::estimateCost));
    }

    @Test void selfPayingEstimateIsSumOfItems() {
        TreatmentCourse c = TestFixtures.course(TestFixtures.patient("P1"));
        c.addItem(SeedData.annualCheckUp());      // 80
        c.addItem(SeedData.fluVaccine());         // 40
        assertEquals(Money.of(120), c.estimateCost());
        assertEquals(Money.of(120), c.getEstimatedCost());
    }

    @Test void insuredEstimateAppliesCoverSurchargeAndExternalProvider() {
        SeedData.Seeded s = TestFixtures.seeded();
        TreatmentCourse c = TestFixtures.course(s.alice);
        c.addItem(SeedData.kneeArthroscopy());    // 1900 (+190 surcharge)
        c.addItem(SeedData.orthoConsultation());  // 60
        c.addItem(SeedData.ibuprofen());          // 6 (+0.60 surcharge)
        c.addExternalProvider(new ExternalProvider("St Mary's", Money.of(150)));   // BR4
        assertEquals(Money.of("340.60"), c.estimateCost());
        assertEquals(Money.of(1966), c.getCoverAmount());
    }

    @Test void coverIsCappedAtPolicyLimit() {
        SeedData.Seeded s = TestFixtures.seeded();
        TreatmentCourse c = TestFixtures.course(s.alice);
        c.addItem(new Operation("OPX", "Big op", Money.of(4000), "T1", Money.of(1000)));   // 5000
        // cover 2000, surcharge 500 => client pays 3500
        assertEquals(Money.of(3500), c.estimateCost());
    }

    @Test void invalidPolicyMakesClientSelfPaying_A4() {
        SeedData.Seeded s = TestFixtures.seeded();
        s.insurer.revokePolicy("SH-1001");
        TreatmentCourse c = TestFixtures.course(s.alice);
        c.addItem(SeedData.kneeArthroscopy());
        assertEquals(Money.of(1900), c.estimateCost());
    }

    // ---- agree (BR1)
    @Test void agreeActivatesCourseAndSetsStartDate() {
        TreatmentCourse c = TestFixtures.estimatedCourse(TestFixtures.patient("P1"));
        c.agree(TestFixtures.FIXED_START);
        assertEquals(CourseStatus.ACTIVE, c.getStatus());
        assertTrue(c.isAgreed());
        assertEquals(TestFixtures.FIXED_START, c.getStartDate());
    }

    @Test void agreeWithoutEstimateViolatesPrecondition() {
        TreatmentCourse c = TestFixtures.course(TestFixtures.patient("P1"));
        c.addItem(SeedData.annualCheckUp());
        assertEquals("OP-05a", violated(() -> c.agree(TestFixtures.FIXED_START)));
        assertFalse(c.isAgreed());
    }

    @Test void cancelledCourseCannotBeAgreed() {
        TreatmentCourse c = TestFixtures.estimatedCourse(TestFixtures.patient("P1"));
        c.cancel();
        assertEquals("OP-05a", violated(() -> c.agree(TestFixtures.FIXED_START)));
    }

    // ---- changeDuration (BR2)
    @Test void durationCanBeChangedRepeatedly() {
        TreatmentCourse c = TestFixtures.activeCourse(TestFixtures.patient("P1"));
        c.changeDuration(90);
        c.changeDuration(7);
        assertEquals(7, c.getPlannedDuration());
    }

    @Test void nonPositiveDurationViolatesPrecondition() {
        TreatmentCourse c = TestFixtures.activeCourse(TestFixtures.patient("P1"));
        assertEquals("OP-06a", violated(() -> c.changeDuration(0)));
        assertEquals(30, c.getPlannedDuration());
    }

    // ---- complete
    @Test void completeRecordsFinalCostDateAndHistory() {
        Patient p = TestFixtures.patient("P1");
        TreatmentCourse c = TestFixtures.activeCourse(p);
        LocalDate end = TestFixtures.FIXED_START.plusDays(20);
        c.complete(Money.of(95), end);
        assertEquals(CourseStatus.COMPLETED, c.getStatus());
        assertEquals(Money.of(95), c.getFinalCost());
        assertEquals(end, c.getCompletionDate());
        assertEquals(1, p.getMedicalRecord().getTreatments(ItemType.CHECKUP, end, end).size());
    }

    @Test void completeBeforeStartDateViolatesPrecondition() {
        TreatmentCourse c = TestFixtures.activeCourse(TestFixtures.patient("P1"));
        assertEquals("OP-07a", violated(() -> c.complete(Money.of(10), TestFixtures.FIXED_START.minusDays(1))));
    }

    @Test void proposedCourseCannotBeCompleted() {
        TreatmentCourse c = TestFixtures.estimatedCourse(TestFixtures.patient("P1"));
        assertEquals("OP-07a", violated(() -> c.complete(Money.of(10), TestFixtures.FIXED_START)));
    }

    // ---- cancel / restart (BR5)
    @Test void cancelThenRestartAddsRestartFee() {
        TreatmentCourse c = TestFixtures.activeCourse(TestFixtures.patient("P1"));    // estimate 80
        c.cancel();
        assertEquals(CourseStatus.CANCELLED, c.getStatus());
        Money fee = c.restart(TestFixtures.FIXED_START.plusDays(10));
        assertEquals(TreatmentCourse.RESTART_FEE, fee);
        assertEquals(CourseStatus.ACTIVE, c.getStatus());
        assertEquals(Money.of(155), c.getEstimatedCost());
    }

    @Test void onlyCancelledCourseCanBeRestarted() {
        TreatmentCourse c = TestFixtures.activeCourse(TestFixtures.patient("P1"));
        assertEquals("OP-09a", violated(() -> c.restart(TestFixtures.FIXED_START)));
    }

    @Test void completedCourseCannotBeCancelled() {
        TreatmentCourse c = TestFixtures.activeCourse(TestFixtures.patient("P1"));
        c.complete(Money.of(80), TestFixtures.FIXED_START);
        assertEquals("OP-08a", violated(c::cancel));
    }

    // ---- practitioners / prescriptions
    @Test void involvedPractitionersMustBeDistinctFromContact() {
        TreatmentCourse c = TestFixtures.course(TestFixtures.patient("P1"));
        Practitioner other = new Consultant("C2", "Dr O", "1", "o@x", "L", "Cardiology", "Clinic");
        c.involve(other);
        assertEquals(2, c.getAllPractitioners().size());
        assertEquals("OP-02c", violated(() -> c.involve(other)));
        assertEquals("OP-02c", violated(() -> c.involve(c.getContact())));
    }

    @Test void repeatPrescriptionOnlyForActiveCourseWithMedicine() {
        Patient p = TestFixtures.patient("P1");
        TreatmentCourse c = TestFixtures.activeCourse(p);          // check-up only, no medicine
        assertEquals("OP-12b", violated(() -> c.generateRepeatPrescription("RX1", 28, TestFixtures.FIXED_START)));
        c.addItem(SeedData.ibuprofen());
        RepeatPrescription rx = c.generateRepeatPrescription("RX1", 28, TestFixtures.FIXED_START);
        assertEquals(1, rx.getMedicines().size());
        assertEquals(1, c.getPrescriptions().size());
        TreatmentCourse proposed = TestFixtures.course(p);
        assertEquals("OP-12a", violated(() -> proposed.generateRepeatPrescription("RX2", 7, TestFixtures.FIXED_START)));
    }
}

lhm/BridgeNotificationTest.java
Explanation: 6 tests of the Bridge: mock implementor, e-mail and SMS, null sender, missing address, refined abstractions, sentOn.
package lhm;

import lhm.app.SeedData;
import lhm.model.*;
import lhm.notification.*;
import lhm.ocl.ConstraintViolationException;
import org.junit.jupiter.api.Test;

import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/** Tests of the Bridge pattern: abstraction and implementor tested independently. */
class BridgeNotificationTest {

    /** A mock implementor - shows the channel can be replaced without touching Notification classes. */
    static class MockSender implements MessageSender {
        final List<String> received = new ArrayList<>();
        @Override public void deliver(Person r, String m) { received.add(r.getName() + ":" + m); }
        @Override public String channelName() { return "MOCK"; }
    }

    @Test void notificationDelegatesDeliveryToAnyImplementor() {
        MockSender mock = new MockSender();
        Patient p = TestFixtures.patient("P1");
        new GeneralNotification(mock, "hello").send(p);
        assertEquals(1, mock.received.size());
        assertTrue(mock.received.get(0).contains("hello"));
    }

    @Test void sameNotificationWorksOverEmailAndSms() {
        Patient p = TestFixtures.patient("P1");
        EmailSender email = new EmailSender();
        SMSSender sms = new SMSSender();
        new GeneralNotification(email, "x").send(p);
        new GeneralNotification(sms, "x").send(p);
        assertTrue(email.getOutbox().get(0).startsWith("EMAIL to t@example.com"));
        assertTrue(sms.getOutbox().get(0).startsWith("SMS to 0700"));
    }

    @Test void notificationWithoutSenderViolatesINV11() {
        assertEquals("INV-11", assertThrows(ConstraintViolationException.class,
                () -> new GeneralNotification(null, "x")).getConstraintName());
    }

    @Test void deliveryToRecipientWithoutAddressIsRejected() {
        Patient noEmail = new Patient("P2", "No Mail", "0700", null, "L", java.time.LocalDate.of(1990, 1, 1));
        assertThrows(ConstraintViolationException.class,
                () -> new GeneralNotification(new EmailSender(), "x").send(noEmail));
    }

    @Test void refinedAbstractionsComposeDifferentContent() {
        MockSender mock = new MockSender();
        Patient p = TestFixtures.patient("P1");
        TreatmentCourse c = TestFixtures.course(p);
        new TreatmentUpdateNotification(mock, c, "started").send(p);
        Prescription rx = new Prescription("RX9", java.time.LocalDate.now(), List.of(SeedData.ibuprofen()));
        new PrescriptionNotification(mock, rx).send(p);
        assertTrue(mock.received.get(0).contains("started"));
        assertTrue(mock.received.get(1).contains("RX9"));
    }

    @Test void sentOnIsSetAfterSend() {
        Notification n = new GeneralNotification(new MockSender(), "x");
        assertNull(n.getSentOn());
        n.send(TestFixtures.patient("P1"));
        assertNotNull(n.getSentOn());
    }
}

lhm/LHMSystemIntegrationTest.java
Explanation: 14 integration tests of UC-01 through the facade: main scenario and alternative flows A1-A5, invoices, restart, prescriptions, site-manager list, extra practitioner, notifications, not-found handling.
package lhm;

import lhm.app.SeedData;
import lhm.model.*;
import lhm.ocl.ConstraintViolationException;
import lhm.service.LHMSystem;
import lhm.service.LHMSystem.AppointmentType;
import lhm.service.NotFoundException;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;

import static org.junit.jupiter.api.Assertions.*;

/** Integration tests of UC-01 through the facade: main scenario and alternative flows A1-A5. */
class LHMSystemIntegrationTest {

    private SeedData.Seeded seed;
    private LHMSystem lhm;

    @BeforeEach void setUp() {
        seed = TestFixtures.seeded();
        lhm = seed.system;
    }

    @Test void mainSuccessScenario_insuredPatient() {
        Patient alice = seed.alice;
        Appointment a = lhm.bookAppointment(alice.getPatientId(), AppointmentType.ONLINE, LocalDateTime.now());
        TreatmentCourse c = lhm.startTreatmentCourse(alice.getPatientId(), a.getAppointmentId(), "Orthopaedics", 30);
        assertEquals(AppointmentStatus.CONFIRMED, a.getStatus());
        assertEquals("Dr Amelia Hart", c.getContact().getName());
        assertTrue(lhm.printPatientHistory(alice.getPatientId()).contains("VACCINATION"));
        assertEquals(java.util.List.of("Penicillin"), lhm.checkAllergies(alice.getPatientId()));

        lhm.addTreatmentItem(c.getCourseId(), SeedData.kneeArthroscopy());
        lhm.addTreatmentItem(c.getCourseId(), SeedData.orthoConsultation());
        lhm.addTreatmentItem(c.getCourseId(), SeedData.ibuprofen());
        lhm.addExternalProvider(c.getCourseId(), new ExternalProvider("St Mary's", Money.of(150)));
        assertEquals(Money.of("340.60"), lhm.estimateCost(c.getCourseId()));
        lhm.agreeEstimate(c.getCourseId());

        assertEquals(CourseStatus.ACTIVE, c.getStatus());
        assertTrue(c.isAgreed());
        assertNotNull(c.getStartDate());
        // notifications: patient (SMS preference) and contact practitioner (e-mail)
        assertEquals(1, seed.sms.getOutbox().size());
        assertEquals(1, seed.email.getOutbox().size());
        assertTrue(seed.sms.getOutbox().get(0).contains("treatment has started"));
    }

    @Test void a1_newPatientIsRegisteredWithEmptyHistory() {
        Patient p = lhm.registerPatient("New Person", "0799", "new@example.com", "L",
                LocalDate.of(2000, 2, 2), Channel.EMAIL);
        assertEquals("(no previous treatments)", lhm.printPatientHistory(p.getPatientId()));
        assertTrue(lhm.checkAllergies(p.getPatientId()).isEmpty());
        assertTrue(lhm.findPatient(p.getPatientId()).isPresent());
    }

    @Test void a2_allergyConflictThenPractitionerOverride() {
        TreatmentCourse c = TestFixtures.startedCourse(seed, seed.alice, "Orthopaedics");
        assertThrows(AllergyConflictException.class,
                () -> lhm.addTreatmentItem(c.getCourseId(), SeedData.amoxicillin()));
        lhm.addTreatmentItem(c.getCourseId(), SeedData.amoxicillin(), "Specialist confirmed benefit outweighs risk");
        assertEquals(1, c.getItems().size());
    }

    @Test void a3_noPractitionerAvailable() {
        for (Practitioner p : lhm.getPractitioners()) {
            if (p.getSpecialty().equals("Cardiology")) p.setAvailable(false);
        }
        Appointment a = lhm.bookAppointment(seed.ben.getPatientId(), AppointmentType.WALK_IN, LocalDateTime.now());
        ConstraintViolationException e = assertThrows(ConstraintViolationException.class,
                () -> lhm.startTreatmentCourse(seed.ben.getPatientId(), a.getAppointmentId(), "Cardiology", 10));
        assertEquals("OP-02e", e.getConstraintName());
        assertTrue(lhm.listTreatmentCourses().isEmpty());      // failure post-condition: nothing created
    }

    @Test void a4_revokedPolicyTreatsClientAsSelfPaying() {
        seed.insurer.revokePolicy("SH-1001");
        TreatmentCourse c = TestFixtures.startedCourse(seed, seed.alice, "Orthopaedics");
        lhm.addTreatmentItem(c.getCourseId(), SeedData.kneeArthroscopy());
        assertEquals(Money.of(1900), lhm.estimateCost(c.getCourseId()));
    }

    @Test void a5_clientDeclinesCourseIsCancelledAndNothingBilled() {
        TreatmentCourse c = TestFixtures.startedCourse(seed, seed.ben, "Cardiology");
        lhm.addTreatmentItem(c.getCourseId(), SeedData.annualCheckUp());
        lhm.estimateCost(c.getCourseId());
        lhm.declineEstimate(c.getCourseId());
        assertEquals(CourseStatus.CANCELLED, c.getStatus());
        assertFalse(c.isAgreed());
        assertTrue(lhm.getInvoices().isEmpty());
    }

    @Test void completeTreatmentCreatesClientAndInsurerInvoices() {
        TreatmentCourse c = TestFixtures.startedCourse(seed, seed.alice, "Orthopaedics");
        lhm.addTreatmentItem(c.getCourseId(), SeedData.kneeArthroscopy());
        lhm.estimateCost(c.getCourseId());
        lhm.agreeEstimate(c.getCourseId());
        Invoice inv = lhm.completeTreatment(c.getCourseId(), Money.of(250));
        assertEquals(PayerType.CLIENT, inv.getPayer());
        assertEquals(2, lhm.getInvoices().size());
        assertEquals(PayerType.INSURER, lhm.getInvoices().get(1).getPayer());
        assertEquals(CourseStatus.COMPLETED, c.getStatus());
    }

    @Test void restartAddsFeeThroughFacade() {
        TreatmentCourse c = TestFixtures.startedCourse(seed, seed.ben, "Cardiology");
        lhm.addTreatmentItem(c.getCourseId(), SeedData.annualCheckUp());
        lhm.estimateCost(c.getCourseId());
        lhm.agreeEstimate(c.getCourseId());
        lhm.cancelTreatment(c.getCourseId());
        assertEquals(TreatmentCourse.RESTART_FEE, lhm.restartTreatment(c.getCourseId()));
        assertEquals(Money.of(155), c.getEstimatedCost());
    }

    @Test void repeatPrescriptionCanBeSuspendedAndCancelled() {
        TreatmentCourse c = TestFixtures.startedCourse(seed, seed.alice, "Orthopaedics");
        lhm.addTreatmentItem(c.getCourseId(), SeedData.ibuprofen());
        lhm.estimateCost(c.getCourseId());
        lhm.agreeEstimate(c.getCourseId());
        Prescription rx = lhm.generateRepeatPrescription(c.getCourseId(), 28);
        assertTrue(seed.sms.getOutbox().stream().anyMatch(m -> m.contains(rx.getPrescriptionId())));
        lhm.suspendPrescription(rx.getPrescriptionId());
        assertEquals(PrescriptionStatus.SUSPENDED, rx.getStatus());
        lhm.cancelPrescription(rx.getPrescriptionId());
        assertEquals(PrescriptionStatus.CANCELLED, rx.getStatus());
    }

    @Test void siteManagerSeesAllCourses() {
        TestFixtures.startedCourse(seed, seed.alice, "Orthopaedics");
        TestFixtures.startedCourse(seed, seed.ben, "Cardiology");
        assertEquals(2, lhm.listTreatmentCourses().size());
    }

    @Test void additionalPractitionerForComplexTreatment() {
        TreatmentCourse c = TestFixtures.startedCourse(seed, seed.alice, "Orthopaedics");
        Practitioner extra = lhm.addPractitionerToCourse(c.getCourseId(), "Orthopaedics");
        assertEquals("Dr Lena Fischer", extra.getName());
        assertEquals(2, c.getAllPractitioners().size());
        assertThrows(ConstraintViolationException.class,
                () -> lhm.addPractitionerToCourse(c.getCourseId(), "Orthopaedics"));
    }

    @Test void sendNotificationToPatientAndPractitioner() {
        lhm.sendNotification(seed.alice.getPatientId(), "Your results are ready");
        lhm.sendNotification("S1", "Meeting at 9");
        assertEquals(1, seed.sms.getOutbox().size());
        assertEquals(1, seed.email.getOutbox().size());
        assertThrows(NotFoundException.class, () -> lhm.sendNotification("nobody", "x"));
    }

    @Test void unknownIdsRaiseNotFound() {
        assertThrows(NotFoundException.class, () -> lhm.getPatient("P999"));
        assertThrows(NotFoundException.class, () -> lhm.getCourse("C999"));
        assertThrows(NotFoundException.class, () -> lhm.getAppointment("A999"));
    }

    @Test void appointmentOfAnotherPatientCannotStartCourse() {
        Appointment a = lhm.bookAppointment(seed.ben.getPatientId(), AppointmentType.WALK_IN, LocalDateTime.now());
        assertThrows(ConstraintViolationException.class,
                () -> lhm.startTreatmentCourse(seed.alice.getPatientId(), a.getAppointmentId(), "Orthopaedics", 10));
    }
}

