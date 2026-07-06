[_Lavinia_Hutuleac_Individual_SQL.sql](https://github.com/user-attachments/files/29719788/_Lavinia_Hutuleac_Individual_SQL.sql)
-- CPU4:103 Summative Assessment
-- Lavinia Hutuleac individual SQL: patient analytics, procedure, validation trigger and doctor role
-- Run 01_Shared_NHS_Database.sql first.

USE nhs_group_db;

-- ============================================================
-- QUERY 1: appointment totals for every patient
-- ============================================================
SELECT
    p.PatientID,
    p.PatientName,
    COUNT(a.AppointmentID) AS AppointmentCount
FROM patient AS p
LEFT JOIN appointment AS a
    ON a.PatientID = p.PatientID
GROUP BY p.PatientID, p.PatientName
ORDER BY AppointmentCount DESC, p.PatientID;

-- ============================================================
-- QUERY 2: patients requiring repeated care
-- ============================================================
SELECT
    p.PatientID,
    p.PatientName,
    COUNT(a.AppointmentID) AS AppointmentCount
FROM patient AS p
INNER JOIN appointment AS a
    ON a.PatientID = p.PatientID
GROUP BY p.PatientID, p.PatientName
HAVING COUNT(a.AppointmentID) > 1
ORDER BY AppointmentCount DESC, p.PatientID;

-- ============================================================
-- QUERY 3: detailed appointment history with medications
-- ============================================================
SELECT
    a.AppointmentID,
    p.PatientName,
    d.DoctorName,
    d.DoctorSpecialty,
    c.ClinicName,
    a.AppointmentDate,
    a.AppointmentTime,
    COALESCE(
        GROUP_CONCAT(
            m.MedicationName
            ORDER BY m.MedicationName
            SEPARATOR ', '
        ),
        'No medication'
    ) AS Medications
FROM appointment AS a
INNER JOIN patient AS p
    ON p.PatientID = a.PatientID
INNER JOIN doctor AS d
    ON d.DoctorID = a.DoctorID
INNER JOIN clinic AS c
    ON c.ClinicID = a.ClinicID
LEFT JOIN appointment_medication AS am
    ON am.AppointmentID = a.AppointmentID
LEFT JOIN medication AS m
    ON m.MedicationID = am.MedicationID
GROUP BY
    a.AppointmentID,
    p.PatientName,
    d.DoctorName,
    d.DoctorSpecialty,
    c.ClinicName,
    a.AppointmentDate,
    a.AppointmentTime
ORDER BY a.AppointmentDate, a.AppointmentTime;

-- ============================================================
-- QUERY 4: patients who do not yet have an appointment
-- ============================================================
SELECT
    p.PatientID,
    p.PatientName,
    p.Address
FROM patient AS p
LEFT JOIN appointment AS a
    ON a.PatientID = p.PatientID
WHERE a.AppointmentID IS NULL
ORDER BY p.PatientID;

-- ============================================================
-- QUERY 5: monthly activity summary
-- ============================================================
SELECT
    DATE_FORMAT(a.AppointmentDate, '%Y-%m') AS AppointmentMonth,
    COUNT(*) AS TotalAppointments,
    COUNT(DISTINCT a.PatientID) AS DistinctPatients,
    COUNT(DISTINCT a.DoctorID) AS ActiveDoctors
FROM appointment AS a
GROUP BY DATE_FORMAT(a.AppointmentDate, '%Y-%m')
ORDER BY AppointmentMonth;

-- ============================================================
-- STORED PROCEDURE: parameterised patient care summary
-- ============================================================
DROP PROCEDURE IF EXISTS GetPatientCareSummary;

DELIMITER //

CREATE PROCEDURE GetPatientCareSummary(
    IN p_PatientID CHAR(4)
)
BEGIN
    SELECT
        p.PatientID,
        p.PatientName,
        p.Address,
        a.AppointmentID,
        a.AppointmentDate,
        a.AppointmentTime,
        d.DoctorName,
        d.DoctorSpecialty,
        c.ClinicName,
        a.Notes,
        COALESCE(
            GROUP_CONCAT(
                m.MedicationName
                ORDER BY m.MedicationName
                SEPARATOR ', '
            ),
            'No medication'
        ) AS Medications
    FROM patient AS p
    LEFT JOIN appointment AS a
        ON a.PatientID = p.PatientID
    LEFT JOIN doctor AS d
        ON d.DoctorID = a.DoctorID
    LEFT JOIN clinic AS c
        ON c.ClinicID = a.ClinicID
    LEFT JOIN appointment_medication AS am
        ON am.AppointmentID = a.AppointmentID
    LEFT JOIN medication AS m
        ON m.MedicationID = am.MedicationID
    WHERE p.PatientID = p_PatientID
    GROUP BY
        p.PatientID,
        p.PatientName,
        p.Address,
        a.AppointmentID,
        a.AppointmentDate,
        a.AppointmentTime,
        d.DoctorName,
        d.DoctorSpecialty,
        c.ClinicName,
        a.Notes
    ORDER BY a.AppointmentDate, a.AppointmentTime;
END //

DELIMITER ;

CALL GetPatientCareSummary('P001');

-- ============================================================
-- TRIGGER: prevent appointments being inserted in the past
-- ============================================================
DROP TRIGGER IF EXISTS TRG_PREVENT_PAST_APPOINTMENT;

DELIMITER //

CREATE TRIGGER TRG_PREVENT_PAST_APPOINTMENT
BEFORE INSERT ON appointment
FOR EACH ROW
BEGIN
    IF NEW.AppointmentDate < CURDATE() THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Appointment date cannot be in the past';
    END IF;
END //

DELIMITER ;

-- Successful trigger test: future appointment
INSERT INTO appointment
(AppointmentID, PatientID, DoctorID, ClinicID, AppointmentDate, AppointmentTime, Notes)
VALUES
('A017', 'P011', 'D001', 'C001', DATE_ADD(CURDATE(), INTERVAL 30 DAY), '15:30:00',
 'Trigger-valid future appointment');

-- Intentional failure test. Run separately and capture the error as evidence.
-- INSERT INTO appointment
-- (AppointmentID, PatientID, DoctorID, ClinicID, AppointmentDate, AppointmentTime, Notes)
-- VALUES
-- ('A018', 'P012', 'D002', 'C002', DATE_SUB(CURDATE(), INTERVAL 1 DAY), '12:30:00',
--  'This insert should be rejected');

-- ============================================================
-- SECURITY: doctor role with least-privilege access
-- Run as a MySQL administrative account.
-- ============================================================
DROP ROLE IF EXISTS 'role_nhs_doctor_m1';
CREATE ROLE 'role_nhs_doctor_m1';

GRANT SELECT ON nhs_group_db.patient
TO 'role_nhs_doctor_m1';
GRANT SELECT ON nhs_group_db.doctor
TO 'role_nhs_doctor_m1';
GRANT SELECT ON nhs_group_db.clinic
TO 'role_nhs_doctor_m1';
GRANT SELECT ON nhs_group_db.medication
TO 'role_nhs_doctor_m1';
GRANT SELECT ON nhs_group_db.appointment
TO 'role_nhs_doctor_m1';
GRANT UPDATE (Notes) ON nhs_group_db.appointment
TO 'role_nhs_doctor_m1';
GRANT SELECT, INSERT, DELETE ON nhs_group_db.appointment_medication
TO 'role_nhs_doctor_m1';
GRANT EXECUTE ON PROCEDURE nhs_group_db.GetPatientCareSummary
TO 'role_nhs_doctor_m1';


DROP USER IF EXISTS 'doctor_demo_m1'@'localhost';
CREATE USER 'doctor_demo_m1'@'localhost'
IDENTIFIED BY 'ChangeMe!Doctor2026';
GRANT 'role_nhs_doctor_m1'
TO 'doctor_demo_m1'@'localhost';
SET DEFAULT ROLE 'role_nhs_doctor_m1'
TO 'doctor_demo_m1'@'localhost';

SHOW GRANTS FOR 'role_nhs_doctor_m1';
SHOW GRANTS FOR 'doctor_demo_m1'@'localhost';

-- Connect as doctor_demo_m1 and test:
-- Allowed:
-- SELECT PatientID, PatientName FROM nhs_group_db.patient;
-- UPDATE nhs_group_db.appointment
-- SET Notes = 'Reviewed by doctor role'
-- WHERE AppointmentID = 'A001';
-- Denied (intentional security evidence):
-- DELETE FROM nhs_group_db.patient WHERE PatientID = 'P012';

Query 1 - patients total
<img width="1137" height="956" alt="image" src="https://github.com/user-attachments/assets/1d81bf02-75c6-4a68-849c-a8e609be9ea6" />


Query 2 - repeated care patients
<img width="1256" height="938" alt="image" src="https://github.com/user-attachments/assets/4999216f-dcaa-471c-a35b-a56e82e80d82" />


Query 3 - appoinment history
<img width="1430" height="1500" alt="image" src="https://github.com/user-attachments/assets/b45f933d-2d45-4768-bf70-e3511a12b8e6" />


Query 4 - patient withouth appointments
<img width="1098" height="921" alt="image" src="https://github.com/user-attachments/assets/b9d3c233-20ea-4be7-9b7d-932105bbd4e7" />


Query 5 - monthly activity
<img width="1246" height="921" alt="image" src="https://github.com/user-attachments/assets/e78cc137-f0e3-42de-9448-947b675f42fa" />


Doctor role privileges
<img width="853" height="896" alt="image" src="https://github.com/user-attachments/assets/8029531f-6620-477d-b43a-cdd0620c3080" />


transaction roleback test
<img width="854" height="895" alt="image" src="https://github.com/user-attachments/assets/1f524041-66f8-4986-b483-1677915446e7" />
