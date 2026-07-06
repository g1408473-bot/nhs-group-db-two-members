[Shared_NHS_Database.sql](https://github.com/user-attachments/files/29719653/Shared_NHS_Database.sql)
<img width="871" height="671" alt="Logical ERD" src="https://github.com/user-attachments/assets/6f6562f4-5004-446a-bb2d-afa45d7d209c" />
<img width="871" height="631" alt="Concept ERD" src="https://github.com/user-attachments/assets/94475ffa-4daa-4dcb-a9fc-aa5723c61506" />
<img width="789" height="711" alt="Phisical ERD" src="https://github.com/user-attachments/assets/299bf22e-af6e-4d9a-9c10-9e0c0a742aeb" />
-- CPU4:103 Summative Assessment
-- Shared group database: NHS relational prototype
-- All records are fictional and created solely for academic testing.

DROP DATABASE IF EXISTS nhs_group_db;

CREATE DATABASE nhs_group_db
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE nhs_group_db;

CREATE TABLE patient (
    PatientID CHAR(4) NOT NULL,
    PatientName VARCHAR(100) NOT NULL,
    Address VARCHAR(150) NOT NULL,
    CONSTRAINT PK_PATIENT PRIMARY KEY (PatientID)
) ENGINE = InnoDB;

CREATE TABLE doctor (
    DoctorID CHAR(4) NOT NULL,
    DoctorName VARCHAR(100) NOT NULL,
    DoctorSpecialty VARCHAR(100) NOT NULL,
    CONSTRAINT PK_DOCTOR PRIMARY KEY (DoctorID)
) ENGINE = InnoDB;

CREATE TABLE clinic (
    ClinicID CHAR(4) NOT NULL,
    ClinicName VARCHAR(100) NOT NULL,
    ClinicAddress VARCHAR(150) NOT NULL,
    CONSTRAINT PK_CLINIC PRIMARY KEY (ClinicID)
) ENGINE = InnoDB;

CREATE TABLE medication (
    MedicationID CHAR(4) NOT NULL,
    MedicationName VARCHAR(100) NOT NULL,
    CONSTRAINT PK_MEDICATION PRIMARY KEY (MedicationID),
    CONSTRAINT UQ_MEDICATION_NAME UNIQUE (MedicationName)
) ENGINE = InnoDB;

CREATE TABLE appointment (
    AppointmentID CHAR(4) NOT NULL,
    PatientID CHAR(4) NOT NULL,
    DoctorID CHAR(4) NOT NULL,
    ClinicID CHAR(4) NOT NULL,
    AppointmentDate DATE NOT NULL,
    AppointmentTime TIME NOT NULL,
    Notes VARCHAR(255) NULL,
    CONSTRAINT PK_APPOINTMENT PRIMARY KEY (AppointmentID),
    CONSTRAINT UQ_DOCTOR_APPOINTMENT_SLOT
        UNIQUE (DoctorID, AppointmentDate, AppointmentTime),
    CONSTRAINT FK_APPOINTMENT_PATIENT
        FOREIGN KEY (PatientID) REFERENCES patient(PatientID)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT FK_APPOINTMENT_DOCTOR
        FOREIGN KEY (DoctorID) REFERENCES doctor(DoctorID)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT FK_APPOINTMENT_CLINIC
        FOREIGN KEY (ClinicID) REFERENCES clinic(ClinicID)
        ON UPDATE CASCADE ON DELETE RESTRICT
) ENGINE = InnoDB;

CREATE TABLE appointment_medication (
    AppointmentID CHAR(4) NOT NULL,
    MedicationID CHAR(4) NOT NULL,
    CONSTRAINT PK_APPOINTMENT_MEDICATION
        PRIMARY KEY (AppointmentID, MedicationID),
    CONSTRAINT FK_AM_APPOINTMENT
        FOREIGN KEY (AppointmentID) REFERENCES appointment(AppointmentID)
        ON UPDATE CASCADE ON DELETE CASCADE,
    CONSTRAINT FK_AM_MEDICATION
        FOREIGN KEY (MedicationID) REFERENCES medication(MedicationID)
        ON UPDATE CASCADE ON DELETE RESTRICT
) ENGINE = InnoDB;

INSERT INTO patient (PatientID, PatientName, Address) VALUES
('P001', 'John Smith', '123 Hill Road'),
('P002', 'Mary Jones', '456 Lake Avenue'),
('P003', 'Aisha Khan', '18 Park Lane'),
('P004', 'Daniel Wilson', '72 King Street'),
('P005', 'Sofia Patel', '41 Green Road'),
('P006', 'Oliver Brown', '9 Station View'),
('P007', 'Grace Taylor', '84 Meadow Close'),
('P008', 'Mohammed Ali', '27 Queens Way'),
('P009', 'Emily Davis', '65 Church Road'),
('P010', 'Noah Martin', '11 Victoria Avenue'),
('P011', 'Hannah Clarke', '32 Orchard Drive'),
('P012', 'Leo Thompson', '5 Mill Crescent');

INSERT INTO doctor (DoctorID, DoctorName, DoctorSpecialty) VALUES
('D001', 'Dr Adams', 'Cardiology'),
('D002', 'Dr Brown', 'General Practice'),
('D003', 'Dr Clark', 'Dermatology'),
('D004', 'Dr Evans', 'Neurology'),
('D005', 'Dr Foster', 'Paediatrics'),
('D006', 'Dr Green', 'Orthopaedics'),
('D007', 'Dr Hall', 'Endocrinology'),
('D008', 'Dr Irwin', 'Respiratory Medicine'),
('D009', 'Dr Jones', 'Gastroenterology'),
('D010', 'Dr Lewis', 'Rheumatology');

INSERT INTO clinic (ClinicID, ClinicName, ClinicAddress) VALUES
('C001', 'Clinic A', '10 Main Street'),
('C002', 'Clinic B', '22 River Road'),
('C003', 'North Health Centre', '7 North Road'),
('C004', 'South Medical Centre', '15 South Street'),
('C005', 'Central Clinic', '35 Market Square'),
('C006', 'Westside Practice', '91 West Avenue'),
('C007', 'Eastgate Clinic', '44 East Lane'),
('C008', 'Riverside Centre', '16 Riverside Walk'),
('C009', 'Meadow Health Hub', '29 Meadow Way'),
('C010', 'Victoria Medical Centre', '52 Victoria Road');

INSERT INTO medication (MedicationID, MedicationName) VALUES
('M001', 'Aspirin'),
('M002', 'Beta Blocker'),
('M003', 'Paracetamol'),
('M004', 'Amoxicillin'),
('M005', 'Ibuprofen'),
('M006', 'Metformin'),
('M007', 'Atorvastatin'),
('M008', 'Salbutamol'),
('M009', 'Omeprazole'),
('M010', 'Amlodipine');

INSERT INTO appointment
(AppointmentID, PatientID, DoctorID, ClinicID, AppointmentDate, AppointmentTime, Notes)
VALUES
('A001', 'P001', 'D001', 'C001', '2026-08-03', '10:00:00', 'Cardiology follow-up'),
('A002', 'P002', 'D002', 'C002', '2026-08-04', '09:00:00', 'Initial consultation'),
('A003', 'P001', 'D001', 'C001', '2026-08-10', '11:30:00', 'Blood pressure review'),
('A004', 'P003', 'D003', 'C003', '2026-08-05', '13:00:00', 'Skin assessment'),
('A005', 'P004', 'D004', 'C004', '2026-08-06', '14:00:00', 'Neurology review'),
('A006', 'P005', 'D005', 'C005', '2026-08-07', '10:30:00', 'Paediatric consultation'),
('A007', 'P006', 'D006', 'C006', '2026-08-08', '15:00:00', 'Knee pain review'),
('A008', 'P007', 'D007', 'C007', '2026-08-09', '09:30:00', 'Diabetes assessment'),
('A009', 'P008', 'D008', 'C008', '2026-08-11', '11:00:00', 'Asthma review'),
('A010', 'P009', 'D009', 'C009', '2026-08-12', '12:00:00', 'Digestive symptoms'),
('A011', 'P010', 'D010', 'C010', '2026-08-13', '14:30:00', 'Joint pain assessment'),
('A012', 'P002', 'D002', 'C002', '2026-08-14', '10:00:00', 'Medication review'),
('A013', 'P003', 'D003', 'C003', '2026-08-15', '10:30:00', 'Follow-up examination'),
('A014', 'P004', 'D004', 'C004', '2026-08-16', '11:00:00', 'Test-results review'),
('A015', 'P005', 'D005', 'C005', '2026-08-17', '09:00:00', 'Routine follow-up'),
('A016', 'P006', 'D006', 'C006', '2026-08-18', '13:30:00', 'Mobility review');

INSERT INTO appointment_medication (AppointmentID, MedicationID) VALUES
('A001', 'M001'),
('A001', 'M002'),
('A002', 'M003'),
('A003', 'M001'),
('A003', 'M010'),
('A004', 'M004'),
('A004', 'M005'),
('A005', 'M003'),
('A006', 'M004'),
('A007', 'M005'),
('A008', 'M006'),
('A008', 'M007'),
('A009', 'M008'),
('A010', 'M009'),
('A010', 'M003'),
('A011', 'M005'),
('A012', 'M003'),
('A013', 'M004'),
('A014', 'M003'),
('A015', 'M004'),
('A016', 'M005'),
('A016', 'M003');

-- Verification queries
SHOW TABLES;

SELECT 'patient' AS TableName, COUNT(*) AS RowCount FROM patient
UNION ALL SELECT 'doctor', COUNT(*) FROM doctor
UNION ALL SELECT 'clinic', COUNT(*) FROM clinic
UNION ALL SELECT 'medication', COUNT(*) FROM medication
UNION ALL SELECT 'appointment', COUNT(*) FROM appointment
UNION ALL SELECT 'appointment_medication', COUNT(*) FROM appointment_medication;
