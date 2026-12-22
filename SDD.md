### Module: Technician Assignment (PDL)
```text
PROCEDURE recommendTechnician(complaint)
  INPUT: complaint (Object)
  OUTPUT: first 3 technician(List)

  FOR EACH technician who is available
    match <- 0
    IF technician has the skill for complaint category THEN
      match <- match + 2
    END IF
    IF technician has the same college and block THEN
      match < match + 1
    END IF
    openTasks <- tasks of technician not Completed and not Verified
  END FOR

  SORT by match (highest first), then openTasks (lowest first)
  RETURN first 3 technicians
END PROCEDURE

PROCEDURE Administrator_assignTechnician(complaint, technician)
  INPUT: complaint (Object), technician (Object)
  OUTPUT: status update and notifications

  // allowed while status  is Pending or Assigned
  IF complaint.status = "Pending" OR complaint.status = "Assigned" THEN
    set complaint technician <- technician
    set status <- "Assigned"
    notify technician and student
    RETURN "Success: Technician assigned"
  ELSE
    RETURN "Error: Status must be Pending or Assigned"
  END IF
END PROCEDURE
