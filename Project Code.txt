INCLUDE Irvine32.inc

.data

; ==============================================================
;       FINANCE TRACKER - LEDGER EDITION (v5.2)
;       PKR only + ID search + list + delete
; ==============================================================

MAX_TX EQU 100

personalIncome  DWORD 0
personalExpense DWORD 0
businessIncome  DWORD 0
businessExpense DWORD 0

personalIncomeCount  DWORD 0
personalExpenseCount DWORD 0
businessIncomeCount  DWORD 0
businessExpenseCount DWORD 0

; Lookup tables: index 0..3 = type 1..4
typeTotals DWORD OFFSET personalIncome, OFFSET personalExpense, OFFSET businessIncome, OFFSET businessExpense
typeCounts DWORD OFFSET personalIncomeCount, OFFSET personalExpenseCount, OFFSET businessIncomeCount, OFFSET businessExpenseCount

; ---------------- Transaction history ----------------
txCount DWORD 0
txType  BYTE  MAX_TX DUP(0)      ; 1..4
txAmt   DWORD MAX_TX DUP(0)      ; amount in PKR

; Working variables
curType  DWORD ?
curAmt   DWORD ?
srchId   DWORD ?
srchIdx  DWORD ?
undoId   DWORD ?
lastAmount DWORD 0
listIdx  DWORD ?
listRow  DWORD ?
padW     DWORD ?

; Analytics
highestTx   DWORD 0
totalVolume DWORD 0
avgTx       DWORD 0

totalCount DWORD ?
choice     DWORD ?

; Dashboard / bar helpers
totIncome  DWORD ?
totExpense DWORD ?
dashPct    DWORD ?
barPct     DWORD ?
barFilled  DWORD ?
barCount   DWORD ?

; Report variables
reportIncome       DWORD ?
reportExpense      DWORD ?
reportBalance      SDWORD ?
reportIncCount     DWORD ?
reportExpCount     DWORD ?
reportExpenseRatio DWORD ?
reportTitle        DWORD ?

; ---------------------- LINES -------------------------------
dblLine  BYTE "  ", 63 DUP(205), 0
thinLine BYTE "  ", 63 DUP(196), 0

secAdd  BYTE "  ", 2 DUP(196), " ADD TRANSACTION ", 44 DUP(196), 0
secView BYTE "  ", 2 DUP(196), " VIEW & SEARCH ", 46 DUP(196), 0
secSys  BYTE "  ", 2 DUP(196), " SYSTEM ", 53 DUP(196), 0

; ---------------------- TITLES ------------------------------
mainTitle BYTE "          ", 178, 177, 176, "   F I N A N C E    T R A C K E R   ", 176, 177, 178, 0

personalReport BYTE "        ", 178, 177, 176, "  PERSONAL DETAILED REPORT  ", 176, 177, 178, 0
businessReport BYTE "        ", 178, 177, 176, "  BUSINESS DETAILED REPORT  ", 176, 177, 178, 0
overallReport  BYTE "        ", 178, 177, 176, "  OVERALL DETAILED REPORT   ", 176, 177, 178, 0
statsTitle     BYTE "        ", 178, 177, 176, "  ANALYTICS & STATISTICS    ", 176, 177, 178, 0
exitMsg        BYTE "        ", 178, 177, 176, "   THANK YOU - GOODBYE!   ", 176, 177, 178, 0
searchTitle    BYTE "        ", 178, 177, 176, "  SEARCH TRANSACTION BY ID  ", 176, 177, 178, 0
listTitle      BYTE "        ", 178, 177, 176, "  ALL TRANSACTIONS  ", 176, 177, 178, 0
deleteTitle    BYTE "        ", 178, 177, 176, "  DELETE TRANSACTION BY ID  ", 176, 177, 178, 0

tAdd1 BYTE "        ", 178, 177, 176, "  ADD PERSONAL INCOME   ", 176, 177, 178, 0
tAdd2 BYTE "        ", 178, 177, 176, "  ADD PERSONAL EXPENSE  ", 176, 177, 178, 0
tAdd3 BYTE "        ", 178, 177, 176, "  ADD BUSINESS INCOME   ", 176, 177, 178, 0
tAdd4 BYTE "        ", 178, 177, 176, "  ADD BUSINESS EXPENSE  ", 176, 177, 178, 0
addTitles DWORD OFFSET tAdd1, OFFSET tAdd2, OFFSET tAdd3, OFFSET tAdd4

; type names are padded to 16 characters so the list lines up
tn1 BYTE "Personal Income ", 0
tn2 BYTE "Personal Expense", 0
tn3 BYTE "Business Income ", 0
tn4 BYTE "Business Expense", 0
typeNames DWORD OFFSET tn1, OFFSET tn2, OFFSET tn3, OFFSET tn4

; ---------------------- DASHBOARD ---------------------------
dIncome  BYTE "  ", 254, " INCOME    Rs ", 0
dExpense BYTE "  ", 254, " EXPENSE   Rs ", 0
dBalance BYTE "  ", 254, " BALANCE   Rs ", 0
dSpent   BYTE "  ", 254, " SPENT      ", 0

badgeProfit BYTE "   [ PROFIT ]", 0
badgeLoss   BYTE "   [ LOSS ]", 0
badgeEven   BYTE "   [ EVEN ]", 0

; ---------------------- MENU (each left column = 36 chars) --
mA1 BYTE "    [1]  Personal Income", 12 DUP(' '), 0
mA3 BYTE "[3]  Business Income", 0
mA2 BYTE "    [2]  Personal Expense", 11 DUP(' '), 0
mA4 BYTE "[4]  Business Expense", 0

mV5  BYTE "    [5]  Personal Report", 12 DUP(' '), 0
mV7  BYTE "[7]  Overall Report", 0
mV6  BYTE "    [6]  Business Report", 12 DUP(' '), 0
mV8  BYTE "[8]  Analytics & Stats", 0
mV9  BYTE "    [9]  Search Transaction by ID", 3 DUP(' '), 0
mV10 BYTE "[10] All Transactions", 0

mS11 BYTE "    [11] Undo Last Transaction", 6 DUP(' '), 0
mS13 BYTE "[13] Reset All Records", 0
mS12 BYTE "    [12] Delete Transaction by ID", 3 DUP(' '), 0
mS14 BYTE "[14] Exit Application", 0

prompt    BYTE "  ", 175, " Choose [1-14] : ", 0
amountMsg BYTE "  ", 175, " Enter amount (Rs) : ", 0
curNote   BYTE "  (All amounts are in Pakistani Rupees - PKR)", 0

searchPrompt BYTE "  ", 175, " Enter Transaction ID : ", 0

; ---------------------- REPORT LABELS -----------------------
rIncome  BYTE "  ", 254, " Total Income      Rs ", 0
rExpense BYTE "  ", 254, " Total Expenses    Rs ", 0
rIncCnt  BYTE "  ", 254, " Income Entries    : ", 0
rExpCnt  BYTE "  ", 254, " Expense Entries   : ", 0
rRatio   BYTE "  ", 254, " Spent ", 0
rBalance BYTE "  ", 254, " NET BALANCE       Rs ", 0
pctSign  BYTE "%", 0
naMsg    BYTE " N/A (no income)", 0

profitMsg BYTE "  ", 254, " STATUS            : PROFIT / SURPLUS", 0
lossMsg   BYTE "  ", 254, " STATUS            : LOSS / DEFICIT", 0
evenMsg   BYTE "  ", 254, " STATUS            : BREAK EVEN", 0

; ---------------------- SEARCH / DETAIL LABELS --------------
sId   BYTE "  ", 254, " Transaction ID   : #", 0
sType BYTE "  ", 254, " Type             : ", 0
sAmt  BYTE "  ", 254, " Amount           : Rs ", 0

; ---------------------- LIST LABELS -------------------------
listHeader BYTE "  ID   TYPE", 12 DUP(' '), "  AMOUNT (Rs)", 0
rowLead    BYTE "  #", 0
rowGap     BYTE "  ", 0
rowRs      BYTE "Rs ", 0
listTotMsg BYTE "  Total transactions : ", 0
nextPageMsg BYTE "  -- Press any key for the next page... --", 0

; ---------------------- DELETE LABELS -----------------------
delAskMsg BYTE "  [?] Delete this transaction? (Y/N) : ", 0
delNoMsg  BYTE "  [i] Delete cancelled. Nothing was changed.", 0
delOkMsg1 BYTE "  [OK] Transaction #", 0
delOkMsg2 BYTE " deleted. Later IDs moved down by one.", 0

; ---------------------- MESSAGES ----------------------------
successMsg  BYTE "  [OK] Transaction recorded! Your Transaction ID is #", 0
savedMsg    BYTE "  Saved as : Rs ", 0
invalidMsg  BYTE "  [!] Invalid input: please enter a positive amount.", 0
choiceError BYTE "  [!] Invalid option: please choose between 1 and 14.", 0
overflowMsg BYTE "  [!] Limit reached: maximum allowed total exceeded.", 0
fullMsg     BYTE "  [!] History full: maximum 100 transactions stored.", 0

undoOkMsg  BYTE "  [OK] Transaction #", 0
undoOkMsg2 BYTE " undone! Reversed Rs ", 0
undoNoMsg  BYTE "  [!] Nothing to undo: no transactions recorded.", 0

resetAskMsg BYTE "  [?] Reset all data to 0? (Y/N) : ", 0
resetOkMsg  BYTE "  [OK] All records and counters have been reset!", 0
resetNoMsg  BYTE "  [i] Reset cancelled. Data remains safe.", 0

notFoundMsg BYTE "  [!] Transaction ID not found. Valid IDs: 1 to ", 0
noTxMsg     BYTE "  [!] No transactions recorded yet.", 0

pressMsg BYTE "  Press any key to return...", 0

; ---------------------- STATS LABELS ------------------------
sPInc BYTE "  ", 254, " Personal Income Entries  : ", 0
sPExp BYTE "  ", 254, " Personal Expense Entries : ", 0
sBInc BYTE "  ", 254, " Business Income Entries  : ", 0
sBExp BYTE "  ", 254, " Business Expense Entries : ", 0
sTot  BYTE "  ", 254, " TOTAL ENTRIES            : ", 0
sHigh BYTE "  ", 254, " HIGHEST SINGLE ENTRY     : Rs ", 0
sAvg  BYTE "  ", 254, " AVERAGE ENTRY AMOUNT     : Rs ", 0

.code

; ==============================================================
;   MACROS
; ==============================================================
SetClr MACRO c
    mov eax, c + (black * 16)
    call SetTextColor
ENDM

ColorLine MACRO c, msg
    SetClr c
    mov edx, OFFSET msg
    call WriteString
    call Crlf
ENDM

Item MACRO c, msg
    SetClr c
    mov edx, OFFSET msg
    call WriteString
ENDM

; ==============================================================
;                         MAIN
; ==============================================================

main PROC

    call ShowDashboard

MenuLoop:
    call ReadInt
    jo InvalidChoice

    mov choice, eax

    cmp eax, 1
    je Option1
    cmp eax, 2
    je Option2
    cmp eax, 3
    je Option3
    cmp eax, 4
    je Option4
    cmp eax, 5
    je Option5
    cmp eax, 6
    je Option6
    cmp eax, 7
    je Option7
    cmp eax, 8
    je Option8
    cmp eax, 9
    je Option9
    cmp eax, 10
    je Option10
    cmp eax, 11
    je Option11
    cmp eax, 12
    je Option12
    cmp eax, 13
    je Option13
    cmp eax, 14
    je Option14

    jmp InvalidChoice

Option1:
    mov curType, 1
    call AddAmount
    call ShowDashboard
    jmp MenuLoop

Option2:
    mov curType, 2
    call AddAmount
    call ShowDashboard
    jmp MenuLoop

Option3:
    mov curType, 3
    call AddAmount
    call ShowDashboard
    jmp MenuLoop

Option4:
    mov curType, 4
    call AddAmount
    call ShowDashboard
    jmp MenuLoop

Option5:
    mov eax, personalIncome
    mov ebx, personalExpense
    mov ecx, personalIncomeCount
    mov esi, personalExpenseCount
    mov edx, OFFSET personalReport
    call ShowReport
    call ShowDashboard
    jmp MenuLoop

Option6:
    mov eax, businessIncome
    mov ebx, businessExpense
    mov ecx, businessIncomeCount
    mov esi, businessExpenseCount
    mov edx, OFFSET businessReport
    call ShowReport
    call ShowDashboard
    jmp MenuLoop

Option7:
    mov eax, personalIncome
    add eax, businessIncome
    mov ebx, personalExpense
    add ebx, businessExpense
    mov ecx, personalIncomeCount
    add ecx, businessIncomeCount
    mov esi, personalExpenseCount
    add esi, businessExpenseCount
    mov edx, OFFSET overallReport
    call ShowReport
    call ShowDashboard
    jmp MenuLoop

Option8:
    call ShowStats
    call ShowDashboard
    jmp MenuLoop

Option9:                            ; Search by ID
    call SearchTx
    call ShowDashboard
    jmp MenuLoop

Option10:                           ; All transactions
    call ShowAllTx
    call ShowDashboard
    jmp MenuLoop

Option11:                           ; Undo last
    call UndoLast
    call ShowDashboard
    jmp MenuLoop

Option12:                           ; Delete by ID
    call DeleteTx
    call ShowDashboard
    jmp MenuLoop

Option13:                           ; Reset all
    call ResetAll
    call ShowDashboard
    jmp MenuLoop

InvalidChoice:
    ColorLine lightRed, choiceError
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    call ShowDashboard
    jmp MenuLoop

Option14:                           ; Exit
    call Clrscr
    call Crlf
    ColorLine lightCyan, dblLine
    ColorLine yellow, exitMsg
    ColorLine lightCyan, dblLine
    SetClr lightGray
    exit

main ENDP

; ==============================================================
;   WRITE NUMBER PADDED WITH SPACES: EAX = value, EBX = width
;   (clobbers EAX, EBX, ECX, EDX, ESI)
; ==============================================================

WriteDecPad PROC
    mov padW, ebx
    push eax
    call WriteDec
    pop eax

    mov ecx, 1
DigitLoop:
    cmp eax, 10
    jb DigitDone
    xor edx, edx
    mov esi, 10
    div esi
    inc ecx
    jmp DigitLoop

DigitDone:
    mov eax, padW
    sub eax, ecx
    jle PadDone
    mov ecx, eax
PadLoop:
    push ecx
    mov al, ' '
    call WriteChar
    pop ecx
    loop PadLoop
PadDone:
    ret
WriteDecPad ENDP

; ==============================================================
;   RECOMPUTE HIGHEST SINGLE ENTRY from the history array
; ==============================================================

RecomputeHighest PROC
    mov highestTx, 0
    mov ecx, txCount
    cmp ecx, 0
    je RHDone
    mov esi, 0
RHLoop:
    mov eax, [txAmt + esi*4]
    cmp eax, highestTx
    jbe RHSkip
    mov highestTx, eax
RHSkip:
    inc esi
    loop RHLoop
RHDone:
    ret
RecomputeHighest ENDP

; ==============================================================
;   DRAW BAR: EAX = percent (0..100). 20 cells, colour by level
; ==============================================================

DrawBar PROC
    mov barPct, eax
    mov edx, 0
    mov ebx, 5
    div ebx
    mov barFilled, eax
    mov barCount, 0

    cmp barPct, 50
    jb BarGreen
    cmp barPct, 80
    jb BarYellow
    SetClr lightRed
    jmp BarDraw
BarGreen:
    SetClr lightGreen
    jmp BarDraw
BarYellow:
    SetClr yellow

BarDraw:
FillLoop:
    mov eax, barCount
    cmp eax, barFilled
    jae FillDone
    mov al, 219
    call WriteChar
    inc barCount
    jmp FillLoop

FillDone:
    SetClr gray
EmptyLoop:
    mov eax, barCount
    cmp eax, 20
    jae EmptyDone
    mov al, 176
    call WriteChar
    inc barCount
    jmp EmptyLoop

EmptyDone:
    ret
DrawBar ENDP

; ==============================================================
;                        DASHBOARD
; ==============================================================

ShowDashboard PROC
    call Clrscr

    mov eax, personalIncome
    add eax, businessIncome
    mov totIncome, eax
    mov eax, personalExpense
    add eax, businessExpense
    mov totExpense, eax

    ColorLine lightCyan, dblLine
    ColorLine yellow, mainTitle
    ColorLine lightCyan, dblLine

    ; Income
    Item white, dIncome
    SetClr lightGreen
    mov eax, totIncome
    call WriteDec
    call Crlf

    ; Expense
    Item white, dExpense
    SetClr lightRed
    mov eax, totExpense
    call WriteDec
    call Crlf

    ; Balance + badge
    Item white, dBalance
    mov ebx, totIncome
    sub ebx, totExpense

    cmp ebx, 0
    jg DashProfit
    jl DashLoss

    SetClr yellow
    mov eax, ebx
    call WriteInt
    mov edx, OFFSET badgeEven
    call WriteString
    jmp AfterBalance

DashProfit:
    SetClr lightGreen
    mov eax, ebx
    call WriteInt
    mov edx, OFFSET badgeProfit
    call WriteString
    jmp AfterBalance

DashLoss:
    SetClr lightRed
    mov eax, ebx
    call WriteInt
    mov edx, OFFSET badgeLoss
    call WriteString

AfterBalance:
    call Crlf

    ; Spending bar
    Item white, dSpent

    cmp totIncome, 0
    je DashNoBar

    mov eax, totExpense
    cmp eax, totIncome
    jae DashFull
    mov ebx, 100
    mul ebx
    div totIncome
    jmp DashHave
DashFull:
    mov eax, 100
DashHave:
    mov dashPct, eax
    call DrawBar
    SetClr white
    mov eax, dashPct
    call WriteDec
    mov edx, OFFSET pctSign
    call WriteString
    jmp DashBarEnd

DashNoBar:
    mov eax, 0
    call DrawBar
    SetClr gray
    mov edx, OFFSET naMsg
    call WriteString

DashBarEnd:
    call Crlf
    call Crlf

    ; ---- ADD ----
    ColorLine lightBlue, secAdd
    Item lightGreen, mA1
    Item lightGreen, mA3
    call Crlf
    Item lightRed, mA2
    Item lightRed, mA4
    call Crlf

    call Crlf

    ; ---- VIEW & SEARCH ----
    ColorLine lightBlue, secView
    Item cyan, mV5
    Item lightMagenta, mV7
    call Crlf
    Item cyan, mV6
    Item white, mV8
    call Crlf
    Item yellow, mV9
    Item yellow, mV10
    call Crlf

    call Crlf

    ; ---- SYSTEM ----
    ColorLine lightBlue, secSys
    Item lightCyan, mS11
    Item lightRed, mS13
    call Crlf
    Item lightMagenta, mS12
    Item yellow, mS14
    call Crlf

    ColorLine lightCyan, dblLine

    SetClr lightCyan
    mov edx, OFFSET prompt
    call WriteString
    SetClr white
    ret
ShowDashboard ENDP

; ==============================================================
;       ADD TRANSACTION  (curType = 1..4 set by caller)
; ==============================================================

AddAmount PROC

    cmp txCount, MAX_TX
    jae HistoryFull

    call Clrscr
    call Crlf
    ColorLine lightCyan, dblLine

    SetClr yellow
    mov ebx, curType
    dec ebx
    mov edx, [addTitles + ebx*4]
    call WriteString
    call Crlf

    ColorLine lightCyan, dblLine
    ColorLine gray, curNote
    call Crlf

    ; ---- enter amount ----
    SetClr lightCyan
    mov edx, OFFSET amountMsg
    call WriteString
    SetClr white
    call ReadInt
    jo BadAmount
    cmp eax, 0
    jle BadAmount
    mov curAmt, eax

    ; ---- overflow checks on totals ----
    mov ebx, curType
    dec ebx                         ; EBX = 0..3
    mov esi, [typeTotals + ebx*4]
    mov eax, [esi]
    add eax, curAmt
    jo OverflowError                ; EAX = new total of this category

    mov edi, ebx
    xor edi, 2                      ; partner category (income<->income)
    mov ecx, [typeTotals + edi*4]
    mov ecx, [ecx]
    add ecx, eax
    jo OverflowError

    ; ---- commit totals ----
    mov [esi], eax
    mov esi, [typeCounts + ebx*4]
    inc DWORD PTR [esi]

    ; ---- store in history ----
    mov esi, txCount
    mov eax, curType
    mov BYTE PTR [txType + esi], al
    mov eax, curAmt
    mov [txAmt + esi*4], eax
    inc txCount

    ; ---- highest entry ----
    mov eax, curAmt
    cmp eax, highestTx
    jbe SkipHighestUpdate
    mov highestTx, eax
SkipHighestUpdate:

    ; ---- success message with ID ----
    call Crlf
    SetClr lightGreen
    mov edx, OFFSET successMsg
    call WriteString
    SetClr yellow
    mov eax, txCount
    call WriteDec
    call Crlf

    Item lightGray, savedMsg
    SetClr lightGreen
    mov eax, curAmt
    call WriteDec
    call Crlf
    jmp AddAmountWait

HistoryFull:
    ColorLine lightRed, fullMsg
    jmp AddAmountWait

BadAmount:
    call Crlf
    ColorLine lightRed, invalidMsg
    jmp AddAmountWait

OverflowError:
    call Crlf
    ColorLine lightRed, overflowMsg

AddAmountWait:
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    ret
AddAmount ENDP

; ==============================================================
;   PRINT DETAILS of one transaction (uses srchId and srchIdx)
; ==============================================================

PrintTxDetails PROC
    ; ID
    Item white, sId
    SetClr yellow
    mov eax, srchId
    call WriteDec
    call Crlf

    ; Type
    Item white, sType
    SetClr lightCyan
    mov esi, srchIdx
    movzx ebx, BYTE PTR [txType + esi]
    dec ebx
    mov edx, [typeNames + ebx*4]
    call WriteString
    call Crlf

    ; Amount
    Item white, sAmt
    SetClr lightGreen
    mov esi, srchIdx
    mov eax, [txAmt + esi*4]
    call WriteDec
    call Crlf
    ret
PrintTxDetails ENDP

; ==============================================================
;                SEARCH TRANSACTION BY ID
; ==============================================================

SearchTx PROC
    call Clrscr
    call Crlf
    ColorLine lightCyan, dblLine
    ColorLine yellow, searchTitle
    ColorLine lightCyan, dblLine

    SetClr lightCyan
    mov edx, OFFSET searchPrompt
    call WriteString
    SetClr white
    call ReadInt
    jo SearchNotFound
    cmp eax, 1
    jl SearchNotFound
    cmp eax, txCount
    jg SearchNotFound

    mov srchId, eax
    dec eax
    mov srchIdx, eax

    call Crlf
    call PrintTxDetails
    jmp SearchWait

SearchNotFound:
    call Crlf
    cmp txCount, 0
    je SearchNoTx
    SetClr lightRed
    mov edx, OFFSET notFoundMsg
    call WriteString
    SetClr yellow
    mov eax, txCount
    call WriteDec
    call Crlf
    jmp SearchWait

SearchNoTx:
    ColorLine lightRed, noTxMsg

SearchWait:
    ColorLine lightCyan, dblLine
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    ret
SearchTx ENDP

; ==============================================================
;        PRINT ONE ROW of the transaction list (listIdx)
; ==============================================================

PrintTxRow PROC
    Item lightGray, rowLead

    ; ID, padded to 4
    SetClr yellow
    mov eax, listIdx
    inc eax
    mov ebx, 4
    call WriteDecPad

    ; Type (green = income, red = expense)
    mov esi, listIdx
    movzx ebx, BYTE PTR [txType + esi]
    test bl, 1
    jnz RowIncome
    SetClr lightRed
    jmp RowTypeColorDone
RowIncome:
    SetClr lightGreen
RowTypeColorDone:
    mov esi, listIdx
    movzx ebx, BYTE PTR [txType + esi]
    dec ebx
    mov edx, [typeNames + ebx*4]
    call WriteString

    Item lightGray, rowGap
    Item lightGray, rowRs

    ; Amount
    SetClr white
    mov esi, listIdx
    mov eax, [txAmt + esi*4]
    call WriteDec
    call Crlf
    ret
PrintTxRow ENDP

; ==============================================================
;           VIEW ALL TRANSACTIONS (12 rows per page)
; ==============================================================

ShowAllTx PROC
    mov listIdx, 0

PageLoop:
    call Clrscr
    call Crlf
    ColorLine lightCyan, dblLine
    ColorLine yellow, listTitle
    ColorLine lightCyan, dblLine

    cmp txCount, 0
    je ListEmpty

    ColorLine white, listHeader
    ColorLine lightBlue, thinLine

    mov listRow, 0

RowLoop:
    mov eax, listIdx
    cmp eax, txCount
    jae ListDone

    call PrintTxRow
    inc listIdx
    inc listRow
    cmp listRow, 12
    jb RowLoop

    ; page is full - more rows left?
    mov eax, listIdx
    cmp eax, txCount
    jae ListDone

    SetClr lightGray
    mov edx, OFFSET nextPageMsg
    call WriteString
    call ReadChar
    jmp PageLoop

ListEmpty:
    ColorLine lightRed, noTxMsg
    jmp ListWait

ListDone:
    ColorLine lightBlue, thinLine
    Item white, listTotMsg
    SetClr yellow
    mov eax, txCount
    call WriteDec
    call Crlf

ListWait:
    ColorLine lightCyan, dblLine
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    ret
ShowAllTx ENDP

; ==============================================================
;                DELETE TRANSACTION BY ID
; ==============================================================

DeleteTx PROC
    call Clrscr
    call Crlf
    ColorLine lightCyan, dblLine
    ColorLine yellow, deleteTitle
    ColorLine lightCyan, dblLine

    cmp txCount, 0
    je DelNoTx

    SetClr lightCyan
    mov edx, OFFSET searchPrompt
    call WriteString
    SetClr white
    call ReadInt
    jo DelNotFound
    cmp eax, 1
    jl DelNotFound
    cmp eax, txCount
    jg DelNotFound

    mov srchId, eax
    dec eax
    mov srchIdx, eax

    call Crlf
    call PrintTxDetails
    call Crlf

    SetClr yellow
    mov edx, OFFSET delAskMsg
    call WriteString
    call ReadChar
    call WriteChar
    call Crlf

    cmp al, 'Y'
    je DoDelete
    cmp al, 'y'
    je DoDelete

    ColorLine lightCyan, delNoMsg
    jmp DelWait

DoDelete:
    ; ---- reverse the totals and counter ----
    mov esi, srchIdx
    movzx ebx, BYTE PTR [txType + esi]
    dec ebx                         ; 0..3
    mov eax, [txAmt + esi*4]

    mov edi, [typeTotals + ebx*4]
    mov ecx, [edi]
    sub ecx, eax
    mov [edi], ecx

    mov edi, [typeCounts + ebx*4]
    dec DWORD PTR [edi]

    ; ---- shift later entries down by one ----
    mov esi, srchIdx
ShiftLoop:
    mov eax, esi
    inc eax
    cmp eax, txCount
    jae ShiftDone

    mov bl, [txType + eax]
    mov [txType + esi], bl
    mov edx, [txAmt + eax*4]
    mov [txAmt + esi*4], edx

    inc esi
    jmp ShiftLoop

ShiftDone:
    dec txCount
    call RecomputeHighest

    SetClr lightGreen
    mov edx, OFFSET delOkMsg1
    call WriteString
    SetClr yellow
    mov eax, srchId
    call WriteDec
    SetClr lightGreen
    mov edx, OFFSET delOkMsg2
    call WriteString
    call Crlf
    jmp DelWait

DelNotFound:
    call Crlf
    SetClr lightRed
    mov edx, OFFSET notFoundMsg
    call WriteString
    SetClr yellow
    mov eax, txCount
    call WriteDec
    call Crlf
    jmp DelWait

DelNoTx:
    ColorLine lightRed, noTxMsg

DelWait:
    ColorLine lightCyan, dblLine
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    ret
DeleteTx ENDP

; ==============================================================
;        UNDO LAST TRANSACTION (multi-level, uses history)
; ==============================================================

UndoLast PROC

    cmp txCount, 0
    je NothingToUndo

    mov esi, txCount
    mov undoId, esi
    dec esi                         ; index of last transaction

    movzx ebx, BYTE PTR [txType + esi]
    dec ebx                         ; 0..3
    mov eax, [txAmt + esi*4]
    mov lastAmount, eax

    mov edi, [typeTotals + ebx*4]
    mov ecx, [edi]
    sub ecx, eax
    mov [edi], ecx

    mov edi, [typeCounts + ebx*4]
    dec DWORD PTR [edi]

    dec txCount
    call RecomputeHighest

    SetClr lightGreen
    mov edx, OFFSET undoOkMsg
    call WriteString
    SetClr yellow
    mov eax, undoId
    call WriteDec
    SetClr lightGreen
    mov edx, OFFSET undoOkMsg2
    call WriteString
    SetClr yellow
    mov eax, lastAmount
    call WriteDec
    call Crlf
    jmp UndoWait

NothingToUndo:
    ColorLine lightRed, undoNoMsg

UndoWait:
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    ret
UndoLast ENDP

; ==============================================================
;                           RESET
; ==============================================================

ResetAll PROC

    SetClr yellow
    mov edx, OFFSET resetAskMsg
    call WriteString
    call ReadChar
    call WriteChar
    call Crlf

    cmp al, 'Y'
    je DoReset
    cmp al, 'y'
    je DoReset

    ColorLine lightCyan, resetNoMsg
    jmp ResetWait

DoReset:
    mov personalIncome, 0
    mov personalExpense, 0
    mov businessIncome, 0
    mov businessExpense, 0
    mov personalIncomeCount, 0
    mov personalExpenseCount, 0
    mov businessIncomeCount, 0
    mov businessExpenseCount, 0
    mov highestTx, 0
    mov lastAmount, 0
    mov txCount, 0

    ColorLine lightGreen, resetOkMsg

ResetWait:
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    ret
ResetAll ENDP

; ==============================================================
;                        DETAILED REPORT
;   EAX=income EBX=expense ECX=inc count ESI=exp count EDX=title
; ==============================================================

ShowReport PROC
    mov reportIncome, eax
    mov reportExpense, ebx
    mov reportIncCount, ecx
    mov reportExpCount, esi
    mov reportTitle, edx

    sub eax, ebx
    mov reportBalance, eax

    call Clrscr
    call Crlf

    ColorLine lightCyan, dblLine
    SetClr yellow
    mov edx, reportTitle
    call WriteString
    call Crlf
    ColorLine lightCyan, dblLine

    Item white, rIncome
    SetClr lightGreen
    mov eax, reportIncome
    call WriteDec
    call Crlf

    Item white, rExpense
    SetClr lightRed
    mov eax, reportExpense
    call WriteDec
    call Crlf

    Item lightGray, rIncCnt
    SetClr lightGreen
    mov eax, reportIncCount
    call WriteDec
    call Crlf

    Item lightGray, rExpCnt
    SetClr lightRed
    mov eax, reportExpCount
    call WriteDec
    call Crlf

    Item lightGray, rRatio

    cmp reportIncome, 0
    je NoIncomeForRatio

    mov eax, reportExpense
    mov ebx, 100
    mul ebx
    cmp edx, reportIncome
    jae RatioHuge
    div reportIncome
    jmp RatioDone
RatioHuge:
    mov eax, 99999
RatioDone:
    mov reportExpenseRatio, eax

    cmp eax, 100
    jbe RatioBarOk
    mov eax, 100
RatioBarOk:
    call DrawBar

    SetClr yellow
    mov eax, reportExpenseRatio
    call WriteDec
    mov edx, OFFSET pctSign
    call WriteString
    call Crlf
    jmp AfterRatio

NoIncomeForRatio:
    SetClr gray
    mov edx, OFFSET naMsg
    call WriteString
    call Crlf

AfterRatio:
    ColorLine lightBlue, thinLine

    Item white, rBalance

    cmp reportBalance, 0
    jl NegativeBalance
    SetClr lightGreen
    jmp PrintBalance
NegativeBalance:
    SetClr lightRed
PrintBalance:
    mov eax, reportBalance
    call WriteInt
    call Crlf

    cmp reportBalance, 0
    je BreakEven
    jl ShowLoss

    ColorLine lightGreen, profitMsg
    jmp ReportEnd
ShowLoss:
    ColorLine lightRed, lossMsg
    jmp ReportEnd
BreakEven:
    ColorLine yellow, evenMsg

ReportEnd:
    ColorLine lightCyan, dblLine
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    ret
ShowReport ENDP

; ==============================================================
;                      ANALYTICS & STATS
; ==============================================================

ShowStats PROC
    call Clrscr
    call Crlf

    ColorLine lightCyan, dblLine
    ColorLine yellow, statsTitle
    ColorLine lightCyan, dblLine

    Item lightCyan, sPInc
    SetClr lightGreen
    mov eax, personalIncomeCount
    call WriteDec
    call Crlf

    Item lightCyan, sPExp
    SetClr lightRed
    mov eax, personalExpenseCount
    call WriteDec
    call Crlf

    Item lightMagenta, sBInc
    SetClr green
    mov eax, businessIncomeCount
    call WriteDec
    call Crlf

    Item lightMagenta, sBExp
    SetClr red
    mov eax, businessExpenseCount
    call WriteDec
    call Crlf

    ColorLine lightBlue, thinLine

    mov eax, personalIncomeCount
    add eax, personalExpenseCount
    add eax, businessIncomeCount
    add eax, businessExpenseCount
    mov totalCount, eax

    Item white, sTot
    SetClr yellow
    mov eax, totalCount
    call WriteDec
    call Crlf

    Item white, sHigh
    SetClr lightGreen
    mov eax, highestTx
    call WriteDec
    call Crlf

    mov eax, personalIncome
    add eax, personalExpense
    add eax, businessIncome
    add eax, businessExpense
    mov totalVolume, eax

    cmp totalCount, 0
    je ZeroAverage

    mov eax, totalVolume
    mov edx, 0
    div totalCount
    mov avgTx, eax
    jmp PrintAverage

ZeroAverage:
    mov avgTx, 0

PrintAverage:
    Item white, sAvg
    SetClr lightCyan
    mov eax, avgTx
    call WriteDec
    call Crlf

    ColorLine lightCyan, dblLine
    SetClr lightGray
    mov edx, OFFSET pressMsg
    call WriteString
    call ReadChar
    ret
ShowStats ENDP

END main