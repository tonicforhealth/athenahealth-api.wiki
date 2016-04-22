# Administrative

### GET /departments
`$apiClient->practice($practiceId)->departments();`

### GET /ping
`$apiClient->practice($practiceId)->ping();`

### GET /practiceinfo
`$apiClient->practiceInfo();`

# Appointments

### GET /appointments/{appointmentid}
`$apiClient->practice($practiceId)->appointments()->get($appointmentId);`

# Insurance/Financial

### POST /patients/{patientid}/collectpayment
`$apiClient->practice($practiceId)->patient($patientId)->collectPayment($params);`