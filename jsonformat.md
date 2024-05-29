Function FormatJson(json As String) As String
    Dim formattedJson As String
    Dim indent As String
    Dim inQuotes As Boolean
    Dim char As String
    Dim nextChar As String
    Dim i As Integer

    formattedJson = ""
    indent = ""
    inQuotes = False

    For i = 1 To Len(json)
        char = Mid(json, i, 1)
        
        ' Toggle inQuotes if this character is a quote and the previous character is not an escape character
        If char = """" And (i = 1 Or Mid(json, i - 1, 1) <> "\") Then
            inQuotes = Not inQuotes
        End If
        
        If Not inQuotes Then
            Select Case char
                Case "{", "["
                    formattedJson = formattedJson & char & vbCrLf
                    indent = indent & "    "
                    formattedJson = formattedJson & indent
                Case "}", "]"
                    formattedJson = formattedJson & vbCrLf
                    indent = Left(indent, Len(indent) - 4)
                    formattedJson = formattedJson & indent & char
                Case ","
                    formattedJson = formattedJson & char & vbCrLf & indent
                Case ":"
                    formattedJson = formattedJson & char & " "
                Case Else
                    formattedJson = formattedJson & char
            End Select
        Else
            formattedJson = formattedJson & char
        End If
    Next i

    FormatJson = formattedJson
End Function
