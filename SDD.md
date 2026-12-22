# Smart Hostel Maintenance and Work Order Management System (e-HostelFix)

**BIK20303 Software Design | Group 3 | Section 1**
Prepared for: Dr. Nur Liyana binti Sulaiman

| Name | Matric Number |
|---|---|
| Adham Haikal bin Abul Khair | AI250291 |
| Arinah Husna binti Mohd Noor | AI250059 |
| Mohamad Shair bin Mimhat | AI250162 |
| Haliimatul'Izzaty binti Aswan | AI250105 |

The final report is kept in the `archive/` folder. This file is the living version of the design and is updated through branches and pull requests.

# Chapter 9

### Module: Work Order and Repair Tracking (PDL) (Arin)

#### 1. View Assigned Requests

```text
PROCEDURE ViewAssignedRequests(technicianID)

    INPUT: technicianID (Integer)
    OUTPUT: assignedRequests

    assignedRequests <- GetAssignedRequests(technicianID)

    SORT assignedRequests BY priorityScore DESCENDING

    RETURN assignedRequests

END PROCEDURE
```

#### 2. Update Repair Status

```text
PROCEDURE UpdateRepairStatus(complaint, newStatus)

    INPUT: complaint (Record), newStatus (String)
    OUTPUT: SuccessMessage OR ErrorMessage

    IF newStatus = "Completed" THEN
        RETURN "Please use Mark Completed"

    ELSE IF newStatus = "Assigned" OR
            newStatus = "In Progress" THEN

        complaint.status <- newStatus

        SaveComplaint(complaint)

        NotifyStudent(complaint.studentID, newStatus)

        RETURN "Repair status updated successfully"

    ELSE
        RETURN "Error: Invalid repair status"

    END IF

END PROCEDURE
```

#### 3. Mark Repair as Completed

```text
PROCEDURE MarkCompleted(complaint, repairNote)

    INPUT: complaint (Record), repairNote (String)
    OUTPUT: SuccessMessage OR ErrorMessage

    IF repairNote IS EMPTY THEN
        RETURN "Error: Repair note is required"
    END IF

    AddFaultRecord(complaint)

    complaint.repairNote <- repairNote
    complaint.status <- "Completed"

    SaveComplaint(complaint)

    NotifyStudent(complaint.studentID,
                  "Please verify the completed repair")

    RETURN "Repair marked as completed successfully"

END PROCEDURE
```

#### 4. Track Repair Progress

```text
PROCEDURE TrackRepairProgress(complaint)

    INPUT: complaint (Record)
    OUTPUT: RepairTimeline AND ComplaintDetails

    timeline <- ["Pending", "Assigned", "In Progress",
                 "Completed", "Verified"]

    DISPLAY timeline

    HIGHLIGHT complaint.status ON timeline

    DISPLAY complaint.priority
    DISPLAY complaint.technician
    DISPLAY complaint.complaintDate
    DISPLAY complaint.repairNote

    RETURN RepairTimeline AND ComplaintDetails

END PROCEDURE
```

#### 5. Verify Repair

```text
PROCEDURE VerifyRepair(complaint)

    INPUT: complaint (Record)
    OUTPUT: SuccessMessage OR ErrorMessage

    IF complaint.status = "Completed" THEN

        complaint.status <- "Verified"

        SaveComplaint(complaint)

        NotifyAdministrator("Repair has been verified")

        OPEN FeedbackPage

        RETURN "Repair verified successfully"

    ELSE
        RETURN "Error: Repair is not yet completed"

    END IF

END PROCEDURE
```

