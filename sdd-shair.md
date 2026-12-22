FUNCTION Student.submitComplaint(category, description, severity, safetyRisk, urgency, photograph)
  IF length of description < 10 THEN show error and STOP
  take residential college, hostel block and room from the student record
  IF photograph is selected THEN uploadPhotograph(photograph)
  save Complaint with status "Pending"
  notify administrator of the new complaint
  show complaint ID and priority level
END FUNCTION

FUNCTION Student.uploadPhotograph(photograph)
  show preview
  attach photograph to the complaint
END FUNCTION

FUNCTION Administrator.manageComplaints(college, status)
  list complaints that match college and status (or "All")
  sort by priority score, highest first
END FUNCTION
