FPGA编写规范

reg类型，要命名为r_开头，wire类型要命名w_开头，input类型要命名i_开头，output类型要命名o_开头
输入要给打一拍，命名为ri_开头，输出要ro_开头，然后assign 赋值给o_
状态机编写风格参考如下,参数命名P_开头，使用下面的三段式状态机，状态机命名不许变，需要计数则用r_st_cnt辅助计数

```verilog
module Frame_echo(
	input	wire			i_clk			,
	input	wire			i_rst			,
	input	wire			i_cmd_echo		,
	output	wire	[7:0]	o_echo_data		,
	output	wire			o_echo_valid
    );
//================= assign ===========================
reg ri_cmd_echo;
always @(posedge i_clk) begin
	if(i_rst) begin
		ri_cmd_echo <= 'd0;
	end
	else begin
		ri_cmd_echo <= i_cmd_echo;
	end
end

reg	[7:0]	ro_echo_data	;
reg			ro_echo_valid	;

assign o_echo_data		= ro_echo_data		;
assign o_echo_valid		= ro_echo_valid	    ;
//===========================	parameter	==========================================
localparam		 	P_ST_RST 		= 8'd0 					,
					P_ST_INIT		= 8'd1					,
					P_ST_CMD		= 8'd2					,
					P_ST_ECHO		= 8'd3					,
					P_ST_END		= 8'd4					;
reg	[15:0]	r_st_cnt				;
reg [7:0]	r_st_current,r_st_next	;

always@(posedge i_clk)
begin
    if(i_rst)
        r_st_cnt <= 'd0;
    else if(r_st_current != r_st_next)
        r_st_cnt <= 'd0;
    else
        r_st_cnt <= r_st_cnt + 1;
end
//========================== state machine	=================================
always@(posedge i_clk) begin
    if(i_rst)
        r_st_current <= P_ST_RST;
    else
        r_st_current <= r_st_next;
end

always@(*)
begin
    case(r_st_current)
		P_ST_RST 	:	r_st_next = P_ST_INIT	;
        P_ST_INIT	:	r_st_next = P_ST_CMD	;
        P_ST_CMD	:	r_st_next =	(i_cmd_echo && ~ri_cmd_echo)?P_ST_ECHO:P_ST_CMD	;
        P_ST_ECHO	:	r_st_next = (r_st_cnt == 8'd2)?P_ST_END:P_ST_ECHO;
		P_ST_END	:	r_st_next = P_ST_RST	;

		default			:	r_st_next = P_ST_RST;
    endcase
end

wire [7:0] w_echo_data_array [2:0];

always @(posedge i_clk) begin
	if(i_rst) begin
		ro_echo_data	<= 'd0;
		ro_echo_valid	<= 'd0;
	end
	else begin
		case(r_st_current)
			P_ST_RST 	:
				begin
					ro_echo_data	<= 'd0;
					ro_echo_valid	<= 'd0;
				end
			P_ST_ECHO	:
				begin
					ro_echo_data	<= w_echo_data_array[r_st_cnt];
					ro_echo_valid	<= 'd1;
				end
			P_ST_END	:
				begin
				    ro_echo_valid	<= 'd0;
				end
		endcase
	end
end

assign 	w_echo_data_array[0] = 8'h55;
assign 	w_echo_data_array[1] = 8'hAA;
assign 	w_echo_data_array[2] = 8'hFF;

endmodule
```

<!-- BEGIN AMD_ROSS_EP04_NEW_FPGA_ONLY v1 2026-12-03 -->

# AMD Ross EP04：FPGA 开发工作流（新工程自动采用，保护既有工程）

## 适用条件与既有工程保护

- 本节为工作流规则；上面的用户原有 RTL 命名与 `Frame_echo` 三段式状态机规范完整保留。
- 本节的 EP04 工作流仅在用户明确要求创建/新建 FPGA 工程时自动采用；非 FPGA 任务不采用。
- 已存在的工程默认不迁移、不追加本节规则，不修改 RTL、IP、XDC、工程设置、MCP 配置或工程内文档以完成迁移。
- “新会话”“新任务”“首次打开”“文件日期较新”“工程没有 top/RTL”都不代表工程是新建工程，不用时间戳推断新旧。
- 对已有工程继续按其现有项目规则和用户当前任务执行；项目已经明确采用 EP04 时，继续尊重其项目规则。
- 只有用户明确要求给某个旧工程采用/迁移 EP04，才在该指定工程内启用；不能把一个工程的授权推广到其他工程。
- 如新旧身份影响实际动作且不明确，先只读确认或询问，不默认为新工程。

## 新 FPGA 工程的默认流程

- 在用户明确授权创建新工程后，先完整读取本插件内置的完整规约：`~/.gemini/config/plugins/amd-ross-fpga/references/vivado_fpga_development_prompt.md`。
- 上述规约中的“适用于所有 FPGA 任务”等泛化表述受本节适用条件限制，不能借此扩展到旧工程。
- 先只读分析可用资料，复述器件、Vivado 版本、协议、公共接口、时钟/复位、FIFO/CDC、握手和验证边界；未知的硬件或协议参数先确认，不猜测。
- 新工程初始化时，将完整规约保存为项目 `00_env/vivado_fpga_development_prompt.md`，并创建项目根目录 `AGENTS.md` 引用它及标注“已明确采用 EP04”（兼容 Antigravity 与 Codex 自动发现）；遇到同名用户文件先检查并保留，不静默覆盖。
- 保持 `r_`、`w_`、`i_`、`o_`、`ri_`、`ro_`、`P_` 命名和三段式状态机；固定 `r_st_current`、`r_st_next`、`r_st_cnt`。时钟/复位不能机械当作普通数据打一拍，冲突时说明并确认。
- 按任务类型优先路由到全局 MCP（`amd-vivado`、`amd-doc-search`）与本插件提供的 AMD 官方 Skill（`vivado-ip-configurator`、`vivado-rtl-lint`、`vivado-rtl-elaboration-analysis`、`vivado-simulate-rtl`、`vivado-timing-methodology-checks`、`vivado-revision-control`、`hw-ila-debug`、`hw-vio-debug`）；先核对会话、工程、top、part、fileset 和 Vivado 版本（注意部分 Skill 在旧版 Vivado 如 2022.2 上能力有限，不可用时如实报告并用 Tcl/脚本后备，不声称已调用不可用工具）。
- 仿真、综合、实现、bitstream/PDI 下载及硬件采集，必须先说明命令、范围、影响、保存路径并取得明确授权；创建工程或启用本插件不等于授权运行全部流程。
- 重大接口变更、协议冲突、覆盖用户文件、IP 升级/重生成、缺失模型/约束必须暂停确认。
- 功能结论要求断言、计数、内容比对、实际报告或波形证据；编译通过、历史 PASS 和配置完成不等于当前功能通过。阶段性验收使用 `## Verification` 结构并明确给出 `PASS / PARTIAL / BLOCKED` 结论。
- 多阶段任务在项目内维护进度记录（优先沿用项目已有进度文档路径，新工程可记于 `docs/progress.md`），记录证据、未覆盖项、阻塞项与下一步动作；严禁记录任何密钥、token 或凭据。

<!-- END AMD_ROSS_EP04_NEW_FPGA_ONLY -->
