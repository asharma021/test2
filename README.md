Hi Ben, thanks for adding the Informix user/password. Two values in the EL env file are still placeholders:

INFORMIX_HOST = your_uccx_host → should be thqpipcc.ad.ttb.gov
INFORMIX_SERVER = your_uccx_host_uccx → should be thqpipcc_uccx

I don't have write access to that folder. Could you update those two? Also, is the IBM Informix ODBC driver installed on the GitLab runner (HWPOAAPP05)? Once both are set, I'll run a verify-only test (row counts only, no load).
