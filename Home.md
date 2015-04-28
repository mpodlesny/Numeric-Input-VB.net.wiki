        Public Function pubfncNumericInput(ByVal e As System.Windows.Forms.KeyPressEventArgs, ByVal bPeriod As Boolean, ByVal strVal As String) As Boolean
        Dim bReturn As Boolean = False

        If bPeriod Then 'check to see if the numeric input needs a decimal
            If e.KeyChar = "." Then 'check to see if the character being pressed is a decimal
                If strVal.IndexOf(".") > -1 Then    'check to see if a decimal already exists in the entered number
                    bReturn = True
                End If
            Else
                If Asc(e.KeyChar) <> 8 And Asc(e.KeyChar) <> 127 And Asc(e.KeyChar) <> 13 Then  'check certain non-printable characters which are allowed, i.e. back space key, delete key etc.
                    If Not IsNumeric(e.KeyChar) Then    'is the key that was entered a number?
                        bReturn = True
                    End If
                End If
            End If
        Else
            'no decimal is needed, therefore we check for non printable characters and then for numbers
            If Asc(e.KeyChar) <> 8 And Asc(e.KeyChar) <> 127 And Asc(e.KeyChar) <> 13 Then
                If Not IsNumeric(e.KeyChar) Then
                    bReturn = True
                End If
            End If
        End If

        Return bReturn
    End Function