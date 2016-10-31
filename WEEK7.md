學習SciTE的使用
leo的使用方法
練習範例:
data3 = open("w6_group.txt").read()
group = data3.splitlines()
result_g = []
registered = []
for line in group:
    sline = line.split(",")
    for m in sline:
        result_g.append(m)
print(result_g)

'''
    registered = data.splitlines()[:-1]
not_in_group = [c for c in registered if c not in result_g]
n = 1
for i in not_in_group:
    container3 <= "第"+str(n)+"位: "+ str(i)
    n = n + 1
    container3 <= html.BR()
'''